import 'dart:convert';
import 'dart:io';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_tts/flutter_tts.dart';
import 'package:path_provider/path_provider.dart';

const red = Color(0xFFFF2A2A), gold = Color(0xFFFFC857), bg = Color(0xFF05070F);

void main() => runApp(MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark(useMaterial3: true).copyWith(
        scaffoldBackgroundColor: bg,
        colorScheme: const ColorScheme.dark(primary: red, secondary: gold, surface: bg),
      ),
      builder: (c, w) => Directionality(textDirection: TextDirection.rtl, child: w!),
      home: const Splash(),
    ));

void go(BuildContext c, Widget w) {
  HapticFeedback.lightImpact();
  Navigator.push(c, MaterialPageRoute(builder: (_) => w));
}

class Splash extends StatefulWidget {
  const Splash({super.key});
  @override
  State<Splash> createState() => _SplashState();
}

class _SplashState extends State<Splash> {
  @override
  void initState() {
    super.initState();
    Future.delayed(const Duration(seconds: 2), () {
      if (mounted) Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => const Home()));
    });
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        body: Center(
          child: TweenAnimationBuilder<double>(
            tween: Tween(begin: 0, end: 1),
            duration: const Duration(milliseconds: 1500),
            builder: (_, v, child) => Opacity(opacity: v, child: Transform.scale(scale: 0.8 + v * 0.2, child: child)),
            child: const Text('JESSI', style: TextStyle(fontSize: 64, color: gold, fontWeight: FontWeight.bold,
                shadows: [Shadow(color: red, blurRadius: 30)])),
          ),
        ),
      );
}

class Store {
  static List<Map<String, dynamic>> notes = [];
  static Future<Directory> root() => getApplicationDocumentsDirectory();
  static Future<Directory> files() async => Directory('${(await root()).path}/files').create(recursive: true);
  static Future<void> load() async {
    final f = File('${(await root()).path}/notes.json');
    if (await f.exists()) {
      notes = List<Map<String, dynamic>>.from(jsonDecode(await f.readAsString()));
    }
  }

  static Future<void> _queue = Future.value();
  static Future<void> save() {
    final data = jsonEncode(notes);
    return _queue = _queue.then((_) async {
      final path = '${(await root()).path}/notes.json';
      await File('$path.tmp').writeAsString(data, flush: true);
      await File('$path.tmp').rename(path);
    }).catchError((e) => debugPrint('$e'));
  }
}

class Home extends StatefulWidget {
  const Home({super.key});
  @override
  State<Home> createState() => _HomeState();
}

class _HomeState extends State<Home> {
  String q = '', view = 'all';
  bool ready = false;
  String? error;

  @override
  void initState() {
    super.initState();
    Store.load().then((_) => setState(() => ready = true)).catchError((e) {
      setState(() => error = 'تعذر تحميل الملاحظات: $e');
    });
  }

  Future<void> open(Map<String, dynamic> n) async {
    await Navigator.push(context, MaterialPageRoute(builder: (_) => Editor(note: n)));
    setState(() {});
  }

  @override
  Widget build(BuildContext context) {
    if (!ready) return Scaffold(body: Center(child: error == null ? const CircularProgressIndicator() : Text(error!)));
    final list = Store.notes.where((n) {
      final inView = view == 'trash'
          ? n['trash'] == true
          : n['trash'] != true && (view != 'fav' || n['fav'] == true);
      return inView && '${n['title']} ${n['body']}'.toLowerCase().contains(q.toLowerCase());
    }).toList();
    return Scaffold(
      appBar: AppBar(title: const Text('JESSI NOTES', style: TextStyle(color: gold)), actions: [
        IconButton(tooltip: 'الملفات', icon: const Icon(Icons.folder), onPressed: () => go(context, const Files())),
        IconButton(tooltip: '3B', icon: const Icon(Icons.rocket_launch, color: red), onPressed: () => go(context, const Space())),
      ]),
      floatingActionButton: FloatingActionButton(
        backgroundColor: red,
        onPressed: () {
          final n = <String, dynamic>{'title': '', 'body': '', 'fav': false, 'trash': false};
          Store.notes.insert(0, n);
          open(n);
        },
        child: const Icon(Icons.add),
      ),
      body: Column(children: [
        Padding(
          padding: const EdgeInsets.all(12),
          child: TextField(
            decoration: const InputDecoration(hintText: 'بحث', prefixIcon: Icon(Icons.search), border: OutlineInputBorder()),
            onChanged: (v) => setState(() => q = v),
          ),
        ),
        Wrap(spacing: 8, children: [
          for (final e in {'all': 'الكل', 'fav': 'المفضلة', 'trash': 'المحذوفات'}.entries)
            ChoiceChip(label: Text(e.value), selected: view == e.key, onSelected: (_) => setState(() => view = e.key)),
        ]),
        Expanded(
          child: ListView.builder(
            itemCount: list.length,
            itemBuilder: (_, i) {
              final n = list[i];
              return Card(
                child: ListTile(
                  title: Text(n['title'] == '' ? 'بدون عنوان' : n['title']),
                  subtitle: Text(n['body'], maxLines: 1, overflow: TextOverflow.ellipsis),
                  onTap: () => open(n),
                  trailing: IconButton(
                    icon: Icon(view == 'trash' ? Icons.restore : Icons.delete_outline),
                    onPressed: () {
                      setState(() => n['trash'] = view != 'trash');
                      Store.save();
                    },
                  ),
                ),
              );
            },
          ),
        ),
      ]),
    );
  }
}

class Editor extends StatefulWidget {
  final Map<String, dynamic> note;
  const Editor({super.key, required this.note});
  @override
  State<Editor> createState() => _EditorState();
}

class _EditorState extends State<Editor> {
  final tts = FlutterTts();

  @override
  void dispose() {
    tts.stop();
    super.dispose();
  }

  void put(String k, Object v) {
    widget.note[k] = v;
    Store.save();
  }

  @override
  Widget build(BuildContext context) {
    final n = widget.note;
    return Scaffold(
      appBar: AppBar(actions: [
        IconButton(icon: Icon(n['fav'] == true ? Icons.star : Icons.star_border, color: gold),
            onPressed: () => setState(() => put('fav', n['fav'] != true))),
        IconButton(icon: const Icon(Icons.volume_up), onPressed: () async {
          final arabic = RegExp(r'[\u0600-\u06FF]').hasMatch(n['body']);
          await tts.setLanguage(arabic ? 'ar' : 'en-US');
          await tts.speak(n['body']);
        }),
        IconButton(icon: const Icon(Icons.stop), onPressed: tts.stop),
      ]),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(children: [
          TextFormField(initialValue: n['title'], onChanged: (v) => put('title', v),
              decoration: const InputDecoration(hintText: 'العنوان')),
          Expanded(
            child: TextFormField(initialValue: n['body'], onChanged: (v) => put('body', v), maxLines: null, expands: true,
                textAlignVertical: TextAlignVertical.top,
                decoration: const InputDecoration(hintText: 'اكتب هنا', border: InputBorder.none)),
          ),
        ]),
      ),
    );
  }
}

class Files extends StatefulWidget {
  const Files({super.key});
  @override
  State<Files> createState() => _FilesState();
}

class _FilesState extends State<Files> {
  List<File> list = [];

  @override
  void initState() {
    super.initState();
    refresh();
  }

  Future<void> refresh() async {
    final d = await Store.files();
    final l = d.listSync().whereType<File>().toList();
    if (mounted) setState(() => list = l);
  }

  Future<void> edit([File? f]) async {
    final name = TextEditingController(text: f?.uri.pathSegments.last ?? 'file.txt');
    final body = TextEditingController(text: f == null ? '' : await f.readAsString());
    if (!mounted) return;
    final ok = await showDialog<bool>(
      context: context,
      builder: (c) => AlertDialog(
        scrollable: true,
        content: Column(mainAxisSize: MainAxisSize.min, children: [
          TextField(controller: name, readOnly: f != null, textDirection: TextDirection.ltr),
          TextField(controller: body, minLines: 8, maxLines: 8),
        ]),
        actions: [TextButton(onPressed: () => Navigator.pop(c, true), child: const Text('حفظ'))],
      ),
    );
    if (ok != true) return;
    var safe = name.text.replaceAll(RegExp(r'[/\\]'), '_').trim();
    if (safe.isEmpty || safe == '.' || safe == '..') safe = 'file.txt';
    var target = f ?? File('${(await Store.files()).path}/$safe');
    if (f == null && await target.exists()) {
      target = File('${target.parent.path}/${DateTime.now().millisecondsSinceEpoch}_$safe');
    }
    await target.writeAsString(body.text);
    await refresh();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('الملفات')),
        floatingActionButton: FloatingActionButton(onPressed: edit, child: const Icon(Icons.note_add)),
        body: ListView(children: [
          for (final f in list)
            ListTile(
              title: Text(f.uri.pathSegments.last),
              subtitle: Text('${f.lengthSync()} bytes'),
              onTap: () => edit(f),
              trailing: IconButton(icon: const Icon(Icons.delete), onPressed: () async {
                final ok = await showDialog<bool>(
                  context: context,
                  builder: (c) => AlertDialog(title: const Text('حذف نهائي؟'), actions: [
                    TextButton(onPressed: () => Navigator.pop(c, true), child: const Text('حذف')),
                  ]),
                );
                if (ok == true) {
                  await f.delete();
                  await refresh();
                }
              }),
            ),
        ]),
      );
}

class Space extends StatefulWidget {
  const Space({super.key});
  @override
  State<Space> createState() => _SpaceState();
}

class _SpaceState extends State<Space> with SingleTickerProviderStateMixin {
  late final AnimationController tick = AnimationController(vsync: this, duration: const Duration(seconds: 40))..repeat();
  final r = Random(7);
  late final List<List<double>> stars = List.generate(500, (_) => [r.nextDouble() * 2 - 1, r.nextDouble() * 2 - 1, r.nextDouble()]);
  double x = 0, y = 0, z = 0;

  @override
  void dispose() {
    tick.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('3B - اسحب للاستكشاف')),
        body: GestureDetector(
          onPanUpdate: (d) => setState(() {
            x += d.delta.dx / 400;
            y += d.delta.dy / 400;
          }),
          child: CustomPaint(size: Size.infinite, painter: Sky(tick, stars, () => [x, y, z])),
        ),
        bottomNavigationBar: SafeArea(
          child: Slider(value: z, max: 3, label: 'تقدم', onChanged: (v) => setState(() => z = v)),
        ),
      );
}

class Sky extends CustomPainter {
  final Animation<double> t;
  final List<List<double>> stars;
  final List<double> Function() cam;
  Sky(this.t, this.stars, this.cam) : super(repaint: t);

  @override
  void paint(Canvas canvas, Size size) {
    final c = cam();
    final p = Paint();
    for (var i = 0; i < stars.length; i++) {
      final s = stars[i];
      final depth = (s[2] - c[2] - t.value) % 1.0 + 0.05;
      final px = ((s[0] + c[0] + 1) % 2 - 1) / depth * size.width / 3 + size.width / 2;
      final py = ((s[1] + c[1] + 1) % 2 - 1) / depth * size.height / 3 + size.height / 2;
      p.color = (i % 25 == 0 ? red : Colors.white).withValues(alpha: (1.05 - depth).clamp(0.1, 1.0));
      canvas.drawCircle(Offset(px, py), min(1 / depth, 4), p);
    }
    final o = Offset(size.width * 0.7 + c[0] * 150, size.height * 0.3 + c[1] * 150);
    p.shader = const RadialGradient(colors: [gold, red, bg], center: Alignment(-0.4, -0.4))
        .createShader(Rect.fromCircle(center: o, radius: 50 + c[2] * 30));
    canvas.drawCircle(o, 50 + c[2] * 30, p);
  }

  @override
  bool shouldRepaint(Sky old) => true;
}

