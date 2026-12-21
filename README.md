import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:math';
import 'package:audioplayers/audioplayers.dart';
import 'package:file_picker/file_picker.dart';
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';
import 'package:flutter/services.dart';
import 'package:open_filex/open_filex.dart';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';

const kBg = Color(0xFF03040A);
const kPanel = Color(0xFF0E1730);
const kCyan = Color(0xFF22E6FF);
const kPurple = Color(0xFFA855F7);
const kGreen = Color(0xFFB7FF35);
const kGold = Color(0xFFFFC857);
const kOrange = Color(0xFFFF873D);
const kRed = Color(0xFFFF202A);
const kWhite = Color(0xFFF4F7FF);

Color fade(Color c, double o) => c.withAlpha((o.clamp(0.0, 1.0) * 255).round());

Future<Directory> rootDir() async {
  final s = await getApplicationSupportDirectory();
  final d = Directory(p.join(s.path, 'JESSI_NOTES'));
  if (!await d.exists()) await d.create(recursive: true);
  return d;
}

Future<File> notesFile() async => File(p.join((await rootDir()).path, 'notes.json'));

class Note {
  final String id, title, body, type;
  final String? path, ext, orig;
  final int? size;
  final bool fav;
  final DateTime created, mod;
  const Note({
    required this.id,
    this.title = '',
    this.body = '',
    this.type = 'text',
    this.path,
    this.ext,
    this.orig,
    this.size,
    this.fav = false,
    required this.created,
    required this.mod,
  });
  Note cp({String? t, String? b, bool? f}) => Note(
    id: id,
    title: t ?? title,
    body: b ?? body,
    type: type,
    path: path,
    ext: ext,
    orig: orig,
    size: size,
    fav: f ?? fav,
    created: created,
    mod: DateTime.now(),
  );
  Map<String, dynamic> toJ() => {
    'id': id,
    'title': title,
    'body': body,
    'type': type,
    'path': path,
    'ext': ext,
    'orig': orig,
    'size': size,
    'fav': fav,
    'created': created.toIso8601String(),
    'mod': mod.toIso8601String(),
  };
  factory Note.fromJ(Map<String, dynamic> j) => Note(
    id: '${j['id']}',
    title: '${j['title'] ?? ''}',
    body: '${j['body'] ?? ''}',
    type: '${j['type'] ?? 'text'}',
    path: j['path'] as String?,
    ext: j['ext'] as String?,
    orig: j['orig'] as String?,
    size: j['size'] is int ? j['size'] as int : int.tryParse('${j['size']}'),
    fav: j['fav'] == true,
    created: DateTime.tryParse('${j['created']}') ?? DateTime.now(),
    mod: DateTime.tryParse('${j['mod']}') ?? DateTime.now(),
  );
}

Future<List<Note>> loadAll() async {
  final f = await notesFile();
  for (final c in [f, File('${f.path}.bak')]) {
    try {
      if (!await c.exists()) continue;
      final raw = await c.readAsString();
      if (raw.trim().isEmpty) continue;
      final list = jsonDecode(raw) as List;
      return list.map((e) => Note.fromJ(Map<String, dynamic>.from(e as Map))).toList();
    } catch (_) { continue; }
  }
  return [];
}

Future<void> saveAll(List<Note> notes) async {
  final f = await notesFile();
  final tmp = File('${f.path}.tmp');
  await tmp.writeAsString(jsonEncode(notes.map((n) => n.toJ()).toList()), flush: true);
  if (await f.exists()) await f.copy('${f.path}.bak');
  try {
    await tmp.rename(f.path);
  } catch (_) {
    if (await f.exists()) await f.delete();
    await tmp.rename(f.path);
  }
}

Future<String> importAttachment(String source, String folder) async {
  final root = await rootDir();
  final dir = Directory(p.join(root.path, 'attachments', folder));
  if (!await dir.exists()) await dir.create(recursive: true);
  final base = p.basename(source);
  final name = '${DateTime.now().microsecondsSinceEpoch}_$base';
  final dest = File(p.join(dir.path, name));
  await File(source).copy(dest.path);
  return 'attachments/$folder/$name';
}

Future<String> resolvePath(String? rel) async {
  if (rel == null || rel.isEmpty) return '';
  if (p.isAbsolute(rel)) return rel;
  return p.join((await rootDir()).path, rel);
}

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  SystemChrome.setPreferredOrientations([DeviceOrientation.portraitUp]);
  runApp(const JApp());
}

class JApp extends StatelessWidget {
  const JApp({super.key});
  @override
  Widget build(BuildContext context) => MaterialApp(
    debugShowCheckedModeBanner: false,
    title: 'JESSI NOTES',
    theme: ThemeData(
      brightness: Brightness.dark,
      scaffoldBackgroundColor: kBg,
      colorScheme: const ColorScheme.dark(primary: kGreen),
    ),
    builder: (_, child) => Directionality(
      textDirection: TextDirection.rtl,
      child: child ?? const SizedBox.shrink(),
    ),
    home: const HomeScreen(),
  );
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});
  @override
  State<HomeScreen> createState() => _HomeState();
}

class _HomeState extends State<HomeScreen> {
  List<Note> notes = [];
  bool loading = true;
  bool favOnly = false;
  final searchCtrl = TextEditingController();

  @override
  void initState() {
    super.initState();
    _refresh();
  }

  Future<void> _refresh() async {
    final list = await loadAll();
    if (!mounted) return;
    setState(() {
      notes = list;
      loading = false;
    });
  }

  @override
  void dispose() {
    searchCtrl.dispose();
    super.dispose();
  }

  List<Note> get visible {
    final q = searchCtrl.text.trim().toLowerCase();
    final l = notes.where((n) {
      if (favOnly && !n.fav) return false;
      if (q.isEmpty) return true;
      return (n.title + n.body + (n.orig ?? '')).toLowerCase().contains(q);
    }).toList();
    l.sort((a, b) => b.mod.compareTo(a.mod));
    return l;
  }

  Future<void> _pick(String type) async {
    try {
      FileType ft = FileType.any;
      List<String>? allowed;
      bool multi = false;
      String folder = 'other';
      if (type == 'image') {
        ft = FileType.image;
        folder = 'images';
      } else if (type == 'audio') {
        ft = FileType.audio;
        folder = 'audio';
      } else if (type == 'doc') {
        ft = FileType.custom;
        allowed = ['pdf', 'doc', 'docx', 'txt', 'ppt', 'pptx', 'xls', 'xlsx'];
        folder = 'documents';
        multi = true;
      } else if (type == 'files') {
        multi = true;
      }

      List<PlatformFile> files = [];
      if (multi) {
        files = await FilePicker.pickFiles(type: ft, allowedExtensions: allowed);
      } else {
        final PlatformFile? single = await FilePicker.pickFile(type: ft);
        if (single != null) files = [single];
      }
      if (files.isEmpty) return;

      final failCount = files.where((f) => f.path == null).length;
      final list = List<Note>.from(notes);
      for (final f in files) {
        if (f.path == null) continue;
        final rel = await importAttachment(f.path!, folder);
        final now = DateTime.now();
        final sz = await File(f.path!).length();
        final storedType = type == 'doc' ? 'document' : type == 'files' ? 'file' : type;
        list.insert(0, Note(
          id: '${now.microsecondsSinceEpoch}_${f.name.hashCode}',
          title: p.basenameWithoutExtension(f.name),
          body: f.name,
          type: storedType,
          path: rel,
          ext: p.extension(f.name).replaceFirst('.', '').toLowerCase(),
          orig: f.name,
          size: sz,
          created: now,
          mod: now,
        ));
      }
      await saveAll(list);
      if (mounted) {
        setState(() => notes = list);
        if (failCount > 0) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text('$failCount ملف لم يتم استيراده')),
          );
        }
      }
    } catch (e) {
      if (!mounted) return;
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('خطأ: $e')),
      );
    }
  }

  Future<void> _open(Note n) async {
    if (n.type == 'text') {
      await Navigator.push(context, MaterialPageRoute(builder: (_) => EditorScreen(existing: n)));
      _refresh();
    } else if (n.type == 'image') {
      await Navigator.push(context, MaterialPageRoute(builder: (_) => ImageScreen(note: n)));
      _refresh();
    } else if (n.type == 'audio') {
      await Navigator.push(context, MaterialPageRoute(builder: (_) => AudioScreen(note: n)));
      _refresh();
    } else {
      final abs = await resolvePath(n.path);
      if (!File(abs).existsSync()) {
        if (!mounted) return;
        ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('الملف غير موجود')));
        return;
      }
      final r = await OpenFilex.open(abs);
      if (r.type != ResultType.done && mounted) {
        ScaffoldMessenger.of(context).showSnackBar(SnackBar(
          content: Text(r.message.isEmpty ? 'لا يوجد تطبيق مناسب لفتح الملف' : r.message),
        ));
      }
    }
  }

  Future<void> _toggleFav(Note n) async {
    final upd = n.cp(f: !n.fav);
    final list = notes.map((x) => x.id == n.id ? upd : x).toList();
    await saveAll(list);
    if (mounted) setState(() => notes = list);
  }

  Future<void> _delete(Note n) async {
    final ok = await showDialog<bool>(
      context: context,
      builder: (c) => AlertDialog(
        backgroundColor: kPanel,
        title: const Text('تأكيد الحذف', style: TextStyle(color: kWhite)),
        content: const Text('هل تريد حذف هذا العنصر؟', style: TextStyle(color: Colors.white70)),
        actions: [
          TextButton(onPressed: () => Navigator.pop(c, false),
            child: const Text('إلغاء', style: TextStyle(color: kCyan))),
          TextButton(onPressed: () => Navigator.pop(c, true),
            child: const Text('حذف', style: TextStyle(color: kRed))),
        ],
      ),
    );
    if (ok != true) return;
    final list = notes.where((x) => x.id != n.id).toList();
    await saveAll(list);
    if (mounted) setState(() => notes = list);
  }

  void _addMenu() {
    showModalBottomSheet(
      context: context,
      backgroundColor: kPanel,
      isScrollControlled: true,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(24)),
      ),
      builder: (sheet) => SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(18),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text('إضافة جديدة',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold, color: kWhite)),
              const SizedBox(height: 14),
              _addOpt('أضف نص', Icons.edit_note, kGreen, () {
                Navigator.pop(sheet);
                Navigator.push(context, MaterialPageRoute(builder: (_) => const EditorScreen()));
                _refresh();
              }),
              _addOpt('أضف صورة', Icons.image_outlined, kCyan, () {
                Navigator.pop(sheet);
                _pick('image');
              }),
              _addOpt('أضف صوت', Icons.headphones, kPurple, () {
                Navigator.pop(sheet);
                _pick('audio');
              }),
              _addOpt('أضف مستند', Icons.description_outlined, kGold, () {
                Navigator.pop(sheet);
                _pick('doc');
              }),
              _addOpt('أضف ملفات', Icons.folder_outlined, kOrange, () {
                Navigator.pop(sheet);
                _pick('files');
              }),
            ],
          ),
        ),
      ),
    );
  }

  Widget _addOpt(String label, IconData icon, Color color, VoidCallback onTap) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 10),
      child: SizedBox(
        height: 60,
        child: NeonBtn(
          color: color,
          onTap: onTap,
          child: Row(
            children: [
              Icon(icon, color: color, size: 26),
              const SizedBox(width: 14),
              Text(label, style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold, color: kWhite)),
            ],
          ),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    final list = visible;
    return Scaffold(
      body: SpaceBg(
        child: SafeArea(
          child: Column(
            children: [
              const SizedBox(height: 14),
              const AnimatedBrand(),
              const SizedBox(height: 8),
              Text('مساحتك الخاصة للأفكار', style: TextStyle(color: fade(kWhite, 0.55), fontSize: 13)),
              const SizedBox(height: 14),
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16),
                child: TextField(
                  controller: searchCtrl,
                  onChanged: (_) => setState(() {}),
                  style: const TextStyle(color: kWhite),
                  decoration: InputDecoration(
                    hintText: 'ابحث في العناوين والمحتوى...',
                    hintStyle: TextStyle(color: fade(kWhite, 0.4)),
                    prefixIcon: const Icon(Icons.search, color: kCyan),
                    filled: true,
                    fillColor: fade(kPanel, 0.85),
                    enabledBorder: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(12),
                      borderSide: BorderSide(color: fade(kCyan, 0.4)),
                    ),
                    focusedBorder: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(12),
                      borderSide: const BorderSide(color: kCyan, width: 2),
                    ),
                  ),
                ),
              ),
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 6),
                child: Row(
                  children: [
                    IconButton(
                      onPressed: () => setState(() => favOnly = !favOnly),
                      icon: Icon(favOnly ? Icons.favorite : Icons.favorite_border, color: kRed),
                    ),
                    const Spacer(),
                    Text('${list.length} عنصر', style: TextStyle(color: fade(kWhite, 0.55), fontSize: 12)),
                  ],
                ),
              ),
              Expanded(
                child: loading
                  ? const Center(child: CircularProgressIndicator(color: kCyan))
                  : list.isEmpty
                    ? Center(child: Text('ابدأ بإضافة أول ملاحظة', style: TextStyle(color: fade(kWhite, 0.55))))
                    : ListView.builder(
                        padding: const EdgeInsets.fromLTRB(14, 4, 14, 110),
                        itemCount: list.length,
                        itemBuilder: (_, i) {
                          final n = list[i];
                          final color = n.type == 'image' ? kCyan
                            : n.type == 'audio' ? kPurple
                            : n.type == 'document' ? kGold
                            : n.type == 'file' ? kOrange
                            : kGreen;
                          final icon = n.type == 'image' ? Icons.image_outlined
                            : n.type == 'audio' ? Icons.headphones
                            : n.type == 'document' ? Icons.description_outlined
                            : n.type == 'file' ? Icons.folder_outlined
                            : Icons.notes;
                          return Container(
                            margin: const EdgeInsets.only(bottom: 10),
                            decoration: BoxDecoration(
                              color: fade(kPanel, 0.9),
                              borderRadius: BorderRadius.circular(14),
                              border: Border.all(color: fade(color, 0.4)),
                            ),
                            child: ListTile(
                              onTap: () => _open(n),
                              leading: Container(
                                width: 44, height: 44,
                                decoration: BoxDecoration(
                                  color: fade(color, 0.15),
                                  borderRadius: BorderRadius.circular(10),
                                  border: Border.all(color: fade(color, 0.5)),
                                ),
                                child: Icon(n.fav ? Icons.favorite : icon, color: n.fav ? kRed : color),
                              ),
                              title: Text(
                                n.title.isEmpty ? 'بدون عنوان' : n.title,
                                style: const TextStyle(color: kWhite, fontWeight: FontWeight.bold),
                                maxLines: 1, overflow: TextOverflow.ellipsis,
                              ),
                              subtitle: Text(
                                n.type == 'text' ? (n.body.isEmpty ? 'فارغة' : n.body) : (n.orig ?? ''),
                                style: TextStyle(color: fade(kWhite, 0.55), fontSize: 12),
                                maxLines: 1, overflow: TextOverflow.ellipsis,
                              ),
                              trailing: PopupMenuButton<String>(
                                icon: const Icon(Icons.more_vert, color: Colors.white70),
                                color: kPanel,
                                onSelected: (v) {
                                  if (v == 'fav') _toggleFav(n);
                                  else if (v == 'del') _delete(n);
                                },
                                itemBuilder: (_) => [
                                  PopupMenuItem(
                                    value: 'fav',
                                    child: Text(n.fav ? 'إزالة من المفضلة' : 'إضافة للمفضلة'),
                                  ),
                                  const PopupMenuItem(
                                    value: 'del',
                                    child: Text('حذف', style: TextStyle(color: kRed)),
                                  ),
                                ],
                              ),
                            ),
                          );
                        },
                      ),
              ),
            ],
          ),
        ),
      ),
      floatingActionButtonLocation: FloatingActionButtonLocation.centerFloat,
      floatingActionButton: SizedBox(
        width: 70, height: 70,
        child: NeonBtn(
          color: kGreen,
          pulse: true,
          onTap: _addMenu,
          child: const Icon(Icons.add, color: kBg, size: 38),
        ),
      ),
    );
  }
}

class AnimatedBrand extends StatefulWidget {
  const AnimatedBrand({super.key});
  @override
  State<AnimatedBrand> createState() => _AnimatedBrandState();
}

class _AnimatedBrandState extends State<AnimatedBrand> with SingleTickerProviderStateMixin {
  late final AnimationController _ctrl;
  @override
  void initState() {
    super.initState();
    _ctrl = AnimationController(vsync: this, duration: const Duration(seconds: 5))..repeat();
  }
  @override
  void dispose() { _ctrl.dispose(); super.dispose(); }
  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _ctrl,
      builder: (_, __) {
        final t = _ctrl.value;
        final bob = sin(t * pi * 2) * 5;
        final swap = (sin(t * pi * 2) + 1) / 2;
        final paletteA = [kCyan, kPurple, kGreen, kGold];
        final paletteB = [kGold, kOrange, kRed, kCyan];
        final jessiColors = List.generate(paletteA.length, (i) => Color.lerp(paletteA[i], paletteB[i], swap)!);
        final midoColors = List.generate(paletteB.length, (i) => Color.lerp(paletteB[i], paletteA[i], swap)!);
        return Column(
          children: [
            Transform.translate(
              offset: Offset(0, bob),
              child: ShaderMask(
                shaderCallback: (r) => LinearGradient(
                  begin: Alignment(-1 + t * 2, 0),
                  end: Alignment(1 + t * 2, 0),
                  colors: jessiColors,
                ).createShader(r),
                child: const Text(
                  'جيسي',
                  style: TextStyle(
                    color: kWhite,
                    fontSize: 44,
                    fontWeight: FontWeight.w900,
                    letterSpacing: 4,
                    shadows: [Shadow(color: kCyan, blurRadius: 20)],
                  ),
                ),
              ),
            ),
            const SizedBox(height: 4),
            Transform.translate(
              offset: Offset(0, -bob * 0.6),
              child: ShaderMask(
                shaderCallback: (r) => LinearGradient(
                  begin: Alignment(1 - t * 2, 0),
                  end: Alignment(-1 - t * 2, 0),
                  colors: midoColors,
                ).createShader(r),
                child: const Text(
                  'مطور ميدو',
                  style: TextStyle(
                    color: kWhite,
                    fontSize: 16,
                    fontWeight: FontWeight.w800,
                    letterSpacing: 2,
                  ),
                ),
              ),
            ),
          ],
        );
      },
    );
  }
}

class _Star3D {
  double x, y, z;
  _Star3D(this.x, this.y, this.z);
}

class SpaceBg extends StatefulWidget {
  final Widget child;
  const SpaceBg({super.key, required this.child});
  @override
  State<SpaceBg> createState() => _SpaceBgState();
}

class _SpaceBgState extends State<SpaceBg> with TickerProviderStateMixin {
  late final Ticker _ticker;
  late final AnimationController _holeCtrl;
  final List<_Star3D> _stars = [];
  final ValueNotifier<int> _repaint = ValueNotifier(0);
  Offset? _touch;
  Duration _lastTick = Duration.zero;
  final Random _rnd = Random(42);
  Size _size = Size.zero;

  @override
  void initState() {
    super.initState();
    for (var i = 0; i < 180; i++) {
      _stars.add(_Star3D(
        _rnd.nextDouble() * 5 - 2.5,
        _rnd.nextDouble() * 5 - 2.5,
        0.1 + _rnd.nextDouble() * 1.9,
      ));
    }
    _holeCtrl = AnimationController(vsync: this, duration: const Duration(seconds: 12))..repeat();
    _ticker = createTicker(_onTick)..start();
  }

  void _onTick(Duration elapsed) {
    final dt = ((elapsed - _lastTick).inMicroseconds / 1e6).clamp(0.0, 0.08);
    _lastTick = elapsed;
    _updateStars(dt);
    _repaint.value++;
  }

  void _updateStars(double dt) {
    if (dt <= 0 || _size.width <= 0) return;
    final fov = _size.shortestSide * 0.9;
    final cx = _size.width / 2;
    final cy = _size.height / 2;
    Offset? touchWorld;
    if (_touch != null) {
      touchWorld = Offset(
        (_touch!.dx - cx) / fov * 1.5,
        (_touch!.dy - cy) / fov * 1.5,
      );
    }
    for (final s in _stars) {
      s.z -= dt * 0.55;
      if (touchWorld != null && s.z > 0.15) {
        final sx = s.x / s.z;
        final sy = s.y / s.z;
        final dx = touchWorld.dx - sx;
        final dy = touchWorld.dy - sy;
        final d2 = dx * dx + dy * dy;
        if (d2 < 0.5) {
          final strength = (0.5 - d2) * 4.0;
          s.x += dx * strength * dt;
          s.y += dy * strength * dt;
        }
      }
      if (s.z < 0.08) {
        s.z = 2.0;
        s.x = _rnd.nextDouble() * 5 - 2.5;
        s.y = _rnd.nextDouble() * 5 - 2.5;
      }
    }
  }

  @override
  void dispose() {
    _ticker.dispose();
    _holeCtrl.dispose();
    _repaint.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (_, constraints) {
        _size = Size(constraints.maxWidth, constraints.maxHeight);
        return Listener(
          behavior: HitTestBehavior.translucent,
          onPointerDown: (e) => _touch = e.localPosition,
          onPointerMove: (e) => _touch = e.localPosition,
          onPointerUp: (_) => _touch = null,
          onPointerCancel: (_) => _touch = null,
          child: Stack(
            fit: StackFit.expand,
            children: [
              const DecoratedBox(
                decoration: BoxDecoration(
                  gradient: RadialGradient(
                    center: Alignment(0, 0),
                    radius: 1.5,
                    colors: [Color(0xFF0A1230), kBg, Color(0xFF000000)],
                  ),
                ),
              ),
              ValueListenableBuilder<int>(
                valueListenable: _repaint,
                builder: (_, __, ___) => CustomPaint(
                  painter: _SpacePainter(
                    stars: _stars,
                    holePhase: _holeCtrl.value,
                  ),
                ),
              ),
              widget.child,
            ],
          ),
        );
      },
    );
  }
}

class _SpacePainter extends CustomPainter {
  final List<_Star3D> stars;
  final double holePhase;
  _SpacePainter({required this.stars, required this.holePhase});

  @override
  void paint(Canvas canvas, Size size) {
    _paintNebula(canvas, size);
    for (final s in stars) {
      if (s.z > 1.0) _paintStar(canvas, size, s);
    }
    _paintBlackHole(canvas, size);
    for (final s in stars) {
      if (s.z <= 1.0) _paintStar(canvas, size, s);
    }
  }

  void _paintNebula(Canvas canvas, Size size) {
    _paintGlow(canvas, Offset(size.width * 0.25, size.height * 0.25), size.width * 0.55, kPurple, 0.14);
    _paintGlow(canvas, Offset(size.width * 0.8, size.height * 0.55), size.width * 0.5, kCyan, 0.11);
    _paintGlow(canvas, Offset(size.width * 0.5, size.height * 0.15), size.width * 0.4, kGold, 0.07);
  }

  void _paintGlow(Canvas canvas, Offset center, double radius, Color color, double opacity) {
    final rect = Rect.fromCircle(center: center, radius: radius);
    final paint = Paint()
      ..shader = RadialGradient(
        colors: [fade(color, opacity), fade(color, 0.0)],
        stops: const [0.0, 1.0],
      ).createShader(rect);
    canvas.drawRect(rect, paint);
  }

  void _paintStar(Canvas canvas, Size size, _Star3D s) {
    if (s.z <= 0.05) return;
    final fov = size.shortestSide * 0.9;
    final cx = size.width / 2;
    final cy = size.height / 2;
    final scale = 1.0 / s.z;
    final sx = cx + s.x * fov * scale;
    final sy = cy + s.y * fov * scale;
    if (sx < -30 || sx > size.width + 30 || sy < -30 || sy > size.height + 30) return;
    final closeness = (1.0 - s.z / 2.0).clamp(0.0, 1.0).toDouble();
    final radius = 0.7 + closeness * 3.2;
    final alpha = 0.25 + closeness * 0.75;
    final paint = Paint()..color = fade(kWhite, alpha);
    canvas.drawCircle(Offset(sx, sy), radius, paint);
    if (s.z < 0.5) {
      final glowPaint = Paint()
        ..color = fade(kCyan, alpha * 0.4)
        ..maskFilter = const MaskFilter.blur(BlurStyle.normal, 6);
      canvas.drawCircle(Offset(sx, sy), radius * 2.2, glowPaint);
    }
  }

  void _paintBlackHole(Canvas canvas, Size size) {
    final cx = size.width * 0.5;
    final cy = size.height * 0.38;
    final baseR = size.shortestSide * 0.09;

    final ringR = baseR * 2.2;
    final ringRect = Rect.fromCircle(center: Offset(cx, cy), radius: ringR);
    final ringPaint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = baseR * 0.5
      ..shader = SweepGradient(
        transform: GradientRotation(holePhase * pi * 2),
        colors: [fade(kCyan, 0.0), fade(kCyan, 0.6), fade(kPurple, 0.7), fade(kGold, 0.5), fade(kCyan, 0.0)],
        stops: const [0.0, 0.25, 0.5, 0.75, 1.0],
      ).createShader(ringRect)
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, baseR * 0.3);
    canvas.drawArc(ringRect, 0, pi * 2, false, ringPaint);

    final innerR = baseR * 1.5;
    final innerRect = Rect.fromCircle(center: Offset(cx, cy), radius: innerR);
    final innerPaint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = baseR * 0.15
      ..shader = SweepGradient(
        transform: GradientRotation(-holePhase * pi * 4),
        colors: [fade(kWhite, 0.8), fade(kGold, 0.9), fade(kCyan, 0.6), fade(kWhite, 0.8)],
      ).createShader(innerRect)
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, baseR * 0.1);
    canvas.drawArc(innerRect, 0, pi * 2, false, innerPaint);

    final corePaint = Paint()
      ..shader = RadialGradient(
        colors: [Colors.black, Colors.black, fade(Colors.black, 0.0)],
        stops: const [0.0, 0.6, 1.0],
      ).createShader(Rect.fromCircle(center: Offset(cx, cy), radius: baseR));
    canvas.drawCircle(Offset(cx, cy), baseR, corePaint);

    for (var i = 0; i < 8; i++) {
      final angle = holePhase * pi * 2 + i * (pi * 2 / 8);
      final dist = baseR * (1.8 + 0.2 * sin(angle * 2 + i));
      final px = cx + cos(angle) * dist;
      final py = cy + sin(angle) * dist;
      final hue = (i * 45 + holePhase * 180) % 360;
      final pColor = HSVColor.fromAHSV(1, hue, 0.7, 1).toColor();
      final pPaint = Paint()..color = fade(pColor, 0.9);
      canvas.drawCircle(Offset(px, py), baseR * 0.09, pPaint);
    }
  }

  @override
  bool shouldRepaint(covariant _SpacePainter old) => true;
}

class NeonBtn extends StatefulWidget {
  final Color color;
  final VoidCallback onTap;
  final Widget child;
  final bool pulse;
  const NeonBtn({super.key, required this.color, required this.onTap, required this.child, this.pulse = false});
  @override
  State<NeonBtn> createState() => _NeonBtnState();
}

class _NeonBtnState extends State<NeonBtn> with TickerProviderStateMixin {
  bool _pressed = false;
  late final AnimationController _pulseCtrl;
  late final AnimationController _colorCtrl;

  @override
  void initState() {
    super.initState();
    _pulseCtrl = AnimationController(vsync: this, duration: const Duration(seconds: 2));
    _colorCtrl = AnimationController(vsync: this, duration: const Duration(seconds: 4))..repeat();
    if (widget.pulse) _pulseCtrl.repeat(reverse: true);
  }

  @override
  void dispose() {
    _pulseCtrl.dispose();
    _colorCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: Listenable.merge([_pulseCtrl, _colorCtrl]),
      builder: (_, __) {
        final t = _colorCtrl.value;
        final baseHue = HSVColor.fromColor(widget.color).hue;
        final shiftedHue = (baseHue + sin(t * pi * 2) * 40 + 360) % 360;
        final dynamicColor = HSVColor.fromAHSV(1, shiftedHue, 0.72, 1).toColor();
        final scale = (widget.pulse ? 1.0 + _pulseCtrl.value * 0.04 : 1.0) * (_pressed ? 0.94 : 1.0);
        return Transform.scale(
          scale: scale,
          child: GestureDetector(
            onTapDown: (_) => setState(() => _pressed = true),
            onTapUp: (_) { setState(() => _pressed = false); widget.onTap(); },
            onTapCancel: () => setState(() => _pressed = false),
            child: CustomPaint(
              painter: _BtnPainter(dynamicColor, _pressed, _pulseCtrl.value),
              child: ClipPath(
                clipper: _CutClipper(),
                child: Container(
                  padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
                  alignment: Alignment.center,
                  child: IconTheme(
                    data: const IconThemeData(color: kWhite),
                    child: DefaultTextStyle(
                      style: const TextStyle(color: kWhite, fontWeight: FontWeight.bold, fontSize: 15),
                      child: widget.child,
                    ),
                  ),
                ),
              ),
            ),
          ),
        );
      },
    );
  }
}

class _CutClipper extends CustomClipper<Path> {
  @override
  Path getClip(Size s) {
    const c = 10.0;
    return Path()
      ..moveTo(c, 0)..lineTo(s.width, 0)
      ..lineTo(s.width, s.height - c)..lineTo(s.width - c, s.height)
      ..lineTo(0, s.height)..lineTo(0, c)..close();
  }
  @override
  bool shouldReclip(covariant CustomClipper<Path> old) => false;
}

class _BtnPainter extends CustomPainter {
  final Color color;
  final bool pressed;
  final double pulse;
  _BtnPainter(this.color, this.pressed, this.pulse);

  Path _path(Size s) {
    const c = 10.0;
    return Path()
      ..moveTo(c, 0)..lineTo(s.width, 0)
      ..lineTo(s.width, s.height - c)..lineTo(s.width - c, s.height)
      ..lineTo(0, s.height)..lineTo(0, c)..close();
  }

  @override
  void paint(Canvas canvas, Size size) {
    final path = _path(size);
    final rect = Offset.zero & size;
    final baseHsv = HSVColor.fromColor(color);
    final secondaryHue = (baseHsv.hue + 90) % 360;
    final secondary = HSVColor.fromAHSV(1, secondaryHue, baseHsv.saturation, baseHsv.value).toColor();

    final glow = Paint()
      ..color = fade(color, pressed ? 0.85 : (0.35 + pulse * 0.25))
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, pressed ? 20 : 12);
    canvas.drawPath(path, glow);

    final fill = Paint()
      ..shader = LinearGradient(
        begin: Alignment.topLeft,
        end: Alignment.bottomRight,
        colors: [
          fade(color, pressed ? 0.42 : 0.28),
          fade(kPanel, 0.9),
          fade(secondary, pressed ? 0.35 : 0.15),
        ],
      ).createShader(rect);
    canvas.drawPath(path, fill);

    final borderCol = Color.lerp(color, kWhite, pressed ? 0.6 : 0.2) ?? color;
    final border = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = pressed ? 2.4 : 1.6
      ..color = fade(borderCol, pressed ? 1.0 : 0.9);
    canvas.drawPath(path, border);
  }

  @override
  bool shouldRepaint(covariant _BtnPainter old) => true;
}

class EditorScreen extends StatefulWidget {
  final Note? existing;
  const EditorScreen({super.key, this.existing});
  @override
  State<EditorScreen> createState() => _EditorScreenState();
}

class _EditorScreenState extends State<EditorScreen> with WidgetsBindingObserver {
  late final TextEditingController titleCtrl;
  late final TextEditingController bodyCtrl;
  late Note note;
  Timer? _debounce;
  Future<void> _chain = Future.value();
  int _rev = 0;
  int _savedRev = 0;
  bool _closing = false;
  String _status = 'جاهز';
  Color _statusColor = Colors.white54;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    final now = DateTime.now();
    note = widget.existing ?? Note(
      id: '${now.microsecondsSinceEpoch}',
      created: now, mod: now, type: 'text',
    );
    titleCtrl = TextEditingController(text: note.title);
    bodyCtrl = TextEditingController(text: note.body);
    titleCtrl.addListener(_changed);
    bodyCtrl.addListener(_changed);
  }

  void _changed() {
    _rev++;
    if (mounted) setState(() { _status = 'جارٍ الحفظ...'; _statusColor = kGold; });
    _debounce?.cancel();
    _debounce = Timer(const Duration(milliseconds: 500), () => _flush());
  }

  Future<void> _flush() async {
    _debounce?.cancel();
    while (_savedRev < _rev) {
      final target = _rev;
      final snap = note.cp(t: titleCtrl.text, b: bodyCtrl.text);
      final task = _chain.catchError((_) {}).then((_) async {
        final all = await loadAll();
        final i = all.indexWhere((n) => n.id == snap.id);
        if (i < 0) all.insert(0, snap); else all[i] = snap;
        await saveAll(all);
        if (target > _savedRev) _savedRev = target;
      });
      _chain = task.catchError((_) {});
      try {
        await task;
      } catch (_) {
        if (mounted) setState(() { _status = 'فشل الحفظ'; _statusColor = kRed; });
        return;
      }
    }
    if (mounted) setState(() { _status = 'تم الحفظ'; _statusColor = kGreen; });
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.inactive || state == AppLifecycleState.paused) {
      _rev++;
      _flush();
    }
  }

  Future<void> _finish() async {
    if (_closing) return;
    _closing = true;
    _rev++;
    await _flush();
    if (_status == 'فشل الحفظ') {
      _closing = false;
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('تعذر الحفظ، حاول مرة أخرى')),
        );
      }
      return;
    }
    if (!mounted) return;
    Navigator.pop(context, note.cp(t: titleCtrl.text, b: bodyCtrl.text));
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _debounce?.cancel();
    titleCtrl.dispose();
    bodyCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return PopScope(
      canPop: false,
      onPopInvokedWithResult: (didPop, _) { if (!didPop) _finish(); },
      child: Scaffold(
        body: SpaceBg(
          child: SafeArea(
            child: Column(
              children: [
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 6),
                  child: Row(
                    children: [
                      IconButton(onPressed: _finish, icon: const Icon(Icons.arrow_back, color: kWhite)),
                      const Expanded(child: Text('محرر الملاحظات',
                        textAlign: TextAlign.center,
                        style: TextStyle(fontSize: 17, fontWeight: FontWeight.bold, color: kWhite))),
                      IconButton(
                        onPressed: () {
                          setState(() { note = note.cp(f: !note.fav); });
                          _changed();
                        },
                        icon: Icon(note.fav ? Icons.favorite : Icons.favorite_border,
                          color: note.fav ? kRed : kWhite),
                      ),
                      IconButton(
                        onPressed: () { _rev++; _flush(); },
                        icon: const Icon(Icons.check_circle_outline, color: kGreen),
                      ),
                    ],
                  ),
                ),
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 16),
                  child: TextField(
                    controller: titleCtrl,
                    style: const TextStyle(color: kWhite, fontSize: 20, fontWeight: FontWeight.bold),
                    decoration: InputDecoration(
                      hintText: 'العنوان...',
                      hintStyle: TextStyle(color: fade(kWhite, 0.4), fontSize: 18),
                      filled: true,
                      fillColor: fade(kPanel, 0.75),
                      enabledBorder: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(12),
                        borderSide: BorderSide(color: fade(kGreen, 0.5)),
                      ),
                      focusedBorder: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(12),
                        borderSide: const BorderSide(color: kGreen, width: 2),
                      ),
                    ),
                  ),
                ),
                const SizedBox(height: 8),
                Expanded(
                  child: Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 16),
                    child: Container(
                      decoration: BoxDecoration(
                        color: fade(kPanel, 0.75),
                        borderRadius: BorderRadius.circular(16),
                        border: Border.all(color: fade(kCyan, 0.4)),
                      ),
                      child: TextField(
                        controller: bodyCtrl,
                        maxLines: null,
                        expands: true,
                        textAlignVertical: TextAlignVertical.top,
                        keyboardType: TextInputType.multiline,
                        cursorColor: kCyan,
                        style: const TextStyle(color: kWhite, fontSize: 16, height: 1.6),
                        decoration: InputDecoration(
                          hintText: 'اكتب أفكارك هنا...',
                          hintStyle: TextStyle(color: fade(kWhite, 0.4)),
                          border: InputBorder.none,
                          contentPadding: const EdgeInsets.all(14),
                        ),
                      ),
                    ),
                  ),
                ),
                Padding(
                  padding: const EdgeInsets.all(12),
                  child: Row(
                    children: [
                      Icon(Icons.cloud_done_outlined, color: _statusColor, size: 18),
                      const SizedBox(width: 6),
                      Text(_status, style: TextStyle(color: _statusColor, fontSize: 12, fontWeight: FontWeight.w600)),
                      const Spacer(),
                      SizedBox(
                        height: 46,
                        child: NeonBtn(
                          color: kGreen,
                          onTap: _finish,
                          child: const Text('حفظ الملاحظة'),
                        ),
                      ),
                    ],
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class ImageScreen extends StatefulWidget {
  final Note note;
  const ImageScreen({super.key, required this.note});
  @override
  State<ImageScreen> createState() => _ImageScreenState();
}

class _ImageScreenState extends State<ImageScreen> {
  late Note note;
  @override
  void initState() { super.initState(); note = widget.note; }
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: Text(note.title.isEmpty ? 'صورة' : note.title, style: const TextStyle(color: kWhite)),
        actions: [
          IconButton(
            onPressed: () async {
              final abs = await resolvePath(note.path);
              if (File(abs).existsSync()) await OpenFilex.open(abs);
            },
            icon: const Icon(Icons.open_in_new, color: kCyan),
          ),
        ],
      ),
      body: FutureBuilder<String>(
        future: resolvePath(note.path),
        builder: (_, snap) {
          final path = snap.data ?? '';
          if (path.isEmpty || !File(path).existsSync()) {
            return const Center(child: Icon(Icons.broken_image, color: Colors.white54, size: 72));
          }
          return Center(
            child: InteractiveViewer(
              minScale: 0.8, maxScale: 5.0,
              child: Image.file(File(path), fit: BoxFit.contain),
            ),
          );
        },
      ),
    );
  }
}

class AudioScreen extends StatefulWidget {
  final Note note;
  const AudioScreen({super.key, required this.note});
  @override
  State<AudioScreen> createState() => _AudioScreenState();
}

class _AudioScreenState extends State<AudioScreen> with SingleTickerProviderStateMixin {
  late Note note;
  final player = AudioPlayer();
  late final AnimationController eq;
  bool playing = false;
  bool _hasStarted = false;
  Duration pos = Duration.zero;
  Duration dur = Duration.zero;
  String? error;

  @override
  void initState() {
    super.initState();
    note = widget.note;
    eq = AnimationController(vsync: this, duration: const Duration(milliseconds: 900));
    player.onPositionChanged.listen((d) { if (mounted) setState(() => pos = d); });
    player.onDurationChanged.listen((d) { if (mounted) setState(() => dur = d); });
    player.onPlayerComplete.listen((_) {
      if (mounted) setState(() { playing = false; pos = Duration.zero; _hasStarted = false; });
      eq.stop();
    });
  }

  Future<void> _toggle() async {
    try {
      if (playing) {
        await player.pause();
        if (mounted) setState(() => playing = false);
        eq.stop();
        return;
      }
      if (!_hasStarted) {
        final abs = await resolvePath(note.path);
        if (!File(abs).existsSync()) {
          if (mounted) setState(() => error = 'الملف غير موجود');
          return;
        }
        await player.play(DeviceFileSource(abs));
        _hasStarted = true;
      } else {
        await player.resume();
      }
      if (mounted) setState(() { playing = true; error = null; });
      eq.repeat();
    } catch (e) {
      if (mounted) setState(() { error = 'تعذر التشغيل: $e'; playing = false; });
      eq.stop();
    }
  }

  String fmt(Duration d) =>
    '${d.inMinutes.toString().padLeft(2, '0')}:${d.inSeconds.remainder(60).toString().padLeft(2, '0')}';

  @override
  void dispose() {
    eq.dispose();
    player.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final maxMs = dur.inMilliseconds.toDouble();
    final safeMax = maxMs > 0 ? maxMs : 1.0;
    final val = pos.inMilliseconds.toDouble().clamp(0.0, safeMax).toDouble();
    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel, foregroundColor: kWhite,
        title: Text(note.title.isEmpty ? 'مشغل الصوت' : note.title,
          style: const TextStyle(color: kWhite)),
      ),
      body: SpaceBg(
        child: SafeArea(
          child: Padding(
            padding: const EdgeInsets.all(22),
            child: Column(
              children: [
                const Spacer(),
                Container(
                  width: 110, height: 110,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    color: fade(kPurple, 0.15),
                    border: Border.all(color: fade(kPurple, 0.6), width: 1.5),
                    boxShadow: [BoxShadow(color: fade(kPurple, 0.35), blurRadius: 24)],
                  ),
                  child: const Icon(Icons.graphic_eq, size: 58, color: kPurple),
                ),
                const SizedBox(height: 22),
                AnimatedBuilder(
                  animation: eq,
                  builder: (_, __) {
                    final t = eq.value * pi * 2;
                    return SizedBox(
                      height: 48,
                      child: Row(
                        mainAxisAlignment: MainAxisAlignment.center,
                        crossAxisAlignment: CrossAxisAlignment.center,
                        children: List.generate(12, (i) {
                          final amp = playing ? (0.25 + ((sin(t + i * 0.7) + 1) / 2) * 0.75) : 0.15;
                          final color = HSVColor.fromAHSV(1, ((i * 28 + eq.value * 200) % 360), 0.75, 1).toColor();
                          return Container(
                            width: 5,
                            height: 12 + amp * 34,
                            margin: const EdgeInsets.symmetric(horizontal: 2.5),
                            decoration: BoxDecoration(
                              borderRadius: BorderRadius.circular(4),
                              color: color,
                              boxShadow: [BoxShadow(color: fade(color, 0.5), blurRadius: 6)],
                            ),
                          );
                        }),
                      ),
                    );
                  },
                ),
                const SizedBox(height: 14),
                Text(note.orig ?? note.title,
                  textAlign: TextAlign.center, maxLines: 2, overflow: TextOverflow.ellipsis,
                  style: const TextStyle(color: kWhite, fontSize: 16, fontWeight: FontWeight.bold)),
                if (error != null) ...[
                  const SizedBox(height: 8),
                  Text(error!, style: const TextStyle(color: kRed)),
                ],
                const SizedBox(height: 14),
                Slider(
                  value: val, max: safeMax, activeColor: kPurple, inactiveColor: Colors.white24,
                  onChanged: (v) => player.seek(Duration(milliseconds: v.toInt())),
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Text(fmt(pos), style: TextStyle(color: fade(kWhite, 0.7), fontSize: 12)),
                    Text(fmt(dur), style: TextStyle(color: fade(kWhite, 0.7), fontSize: 12)),
                  ],
                ),
                const SizedBox(height: 20),
                SizedBox(
                  width: 84, height: 84,
                  child: NeonBtn(
                    color: kPurple,
                    pulse: playing,
                    onTap: _toggle,
                    child: Icon(playing ? Icons.pause : Icons.play_arrow, size: 42, color: kWhite),
                  ),
                ),
                const Spacer(),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
