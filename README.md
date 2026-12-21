<<<FILE:core.dart>>>
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:math';
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';
import 'package:flutter/services.dart';
import 'package:image/image.dart' as img;
import 'package:open_filex/open_filex.dart';
import 'package:path_provider/path_provider.dart';

class C {
  static const bg = Color(0xFF03040A), panel = Color(0xFF0E1730), cyan = Color(0xFF22E6FF), purple = Color(0xFFA855F7),
      green = Color(0xFFB7FF35), gold = Color(0xFFFFC857), orange = Color(0xFFFF873D), red = Color(0xFFFF202A), white = Color(0xFFF4F7FF);
  static const neon = [gold, cyan, purple, green, orange, red];
}

Color al(Color c, double o) => c.withAlpha((o.clamp(0.0, 1.0) * 255).round());
Color hue(Color c, double d) { final h = HSVColor.fromColor(c); return h.withHue((h.hue + d) % 360).toColor(); }
String uid() => '${DateTime.now().microsecondsSinceEpoch}${Random().nextInt(999)}';
IconData typeIcon(String t) => {'text': Icons.notes_rounded, 'image': Icons.image_rounded, 'audio': Icons.graphic_eq_rounded, 'video': Icons.movie_rounded, 'doc': Icons.description_rounded, 'file': Icons.attach_file_rounded, 'code': Icons.code_rounded}[t] ?? Icons.help;
Color typeColor(String t) => {'text': C.cyan, 'image': C.green, 'audio': C.purple, 'video': C.orange, 'doc': C.gold, 'file': C.white, 'code': C.red}[t] ?? C.white;
String typeName(String t) => {'text': 'نص', 'image': 'صورة', 'audio': 'صوت', 'video': 'فيديو', 'doc': 'مستند', 'file': 'ملف', 'code': 'كود'}[t] ?? t;
void toast(BuildContext c, String m) => ScaffoldMessenger.of(c)..hideCurrentSnackBar()..showSnackBar(SnackBar(content: Text(m), backgroundColor: C.panel, behavior: SnackBarBehavior.floating));

Route<T> fx<T>(Widget w) => PageRouteBuilder<T>(
    transitionDuration: const Duration(milliseconds: 300),
    pageBuilder: (_, __, ___) => w,
    transitionsBuilder: (_, a, __, child) {
      final c = CurvedAnimation(parent: a, curve: Curves.easeOutCubic);
      return FadeTransition(opacity: c, child: SlideTransition(position: Tween(begin: const Offset(0, .04), end: Offset.zero).animate(c), child: child));
    });

class Item {
  String id, type, title, content; String? path, thumb; bool fav; List<String> projects; int created, updated; Map<String, dynamic> meta;
  Item({required this.id, required this.type, this.title = '', this.content = '', this.path, this.thumb, this.fav = false, List<String>? projects, int? created, int? updated, Map<String, dynamic>? meta})
      : projects = projects ?? [], created = created ?? DateTime.now().millisecondsSinceEpoch, updated = updated ?? DateTime.now().millisecondsSinceEpoch, meta = meta ?? {};
  Map<String, dynamic> toJson() => {'id': id, 'type': type, 'title': title, 'content': content, 'path': path, 'thumb': thumb, 'fav': fav, 'projects': projects, 'created': created, 'updated': updated, 'meta': meta};
  factory Item.fromJson(Map<String, dynamic> j) => Item(id: j['id'], type: j['type'], title: j['title'] ?? '', content: j['content'] ?? '', path: j['path'], thumb: j['thumb'], fav: j['fav'] ?? false,
      projects: List<String>.from(j['projects'] ?? []), created: j['created'], updated: j['updated'], meta: Map<String, dynamic>.from(j['meta'] ?? {}));
}

class Project {
  String id, name; int color;
  Project(this.id, this.name, this.color);
  Map<String, dynamic> toJson() => {'id': id, 'name': name, 'color': color};
  factory Project.fromJson(Map<String, dynamic> j) => Project(j['id'], j['name'], j['color']);
}

class Store extends ChangeNotifier {
  static final Store I = Store._();
  Store._();
  late Directory dir, media;
  List<Item> items = [];
  List<Project> projects = [];
  Future<void> _q = Future.value();

  Future<void> init() async {
    dir = await getApplicationSupportDirectory();
    media = Directory('${dir.path}/media');
    await media.create(recursive: true);
    for (final n in ['data.json', 'data.json.bak']) {
      try {
        final f = File('${dir.path}/$n');
        if (await f.exists()) {
          final j = jsonDecode(await f.readAsString());
          items = (j['items'] as List).map((e) => Item.fromJson(Map<String, dynamic>.from(e))).toList();
          projects = (j['projects'] as List).map((e) => Project.fromJson(Map<String, dynamic>.from(e))).toList();
          return;
        }
      } catch (_) {}
    }
  }

  Future<bool> save() {
    final c = Completer<bool>();
    _q = _q.then((_) async {
      try {
        final f = File('${dir.path}/data.json'), tmp = File('${dir.path}/data.json.tmp');
        await tmp.writeAsString(jsonEncode({'items': items.map((e) => e.toJson()).toList(), 'projects': projects.map((e) => e.toJson()).toList()}), flush: true);
        if (await f.exists()) await f.copy('${dir.path}/data.json.bak');
        await tmp.rename(f.path);
        c.complete(true);
      } catch (_) { c.complete(false); }
    });
    return c.future;
  }

  Item? byId(String id) { for (final i in items) { if (i.id == id) return i; } return null; }
  Future<bool> upsert(Item i) {
    i.updated = DateTime.now().millisecondsSinceEpoch;
    final k = items.indexWhere((e) => e.id == i.id);
    if (k < 0) { items.insert(0, i); } else { items[k] = i; }
    notifyListeners();
    return save();
  }
  Future<void> remove(Item i) async {
    for (final p in [i.path, i.thumb]) { if (p != null) { try { await File(p).delete(); } catch (_) {} } }
    items.removeWhere((e) => e.id == i.id);
    notifyListeners();
    await save();
  }
  Future<void> addProject(String n, int c) async { projects.add(Project(uid(), n, c)); notifyListeners(); await save(); }
  Future<void> removeProject(Project p) async { projects.removeWhere((e) => e.id == p.id); for (final i in items) { i.projects.remove(p.id); } notifyListeners(); await save(); }
  Future<String> newPath(String ext) async => '${media.path}/${DateTime.now().microsecondsSinceEpoch}.$ext';
  Future<String> importFile(String src) async {
    final e = src.contains('.') ? src.split('.').last : 'bin';
    final p = await newPath(e);
    await File(src).copy(p);
    return p;
  }
}

Uint8List? _thumbJpg(Uint8List b) {
  final im = img.decodeImage(b);
  if (im == null) return null;
  return Uint8List.fromList(img.encodeJpg(img.copyResize(im, width: 240), quality: 80));
}
Future<String?> makeThumb(String path) async {
  try {
    final o = await compute(_thumbJpg, await File(path).readAsBytes());
    if (o == null) return null;
    final p = await Store.I.newPath('jpg');
    await File(p).writeAsBytes(o);
    return p;
  } catch (_) { return null; }
}

Future<void> openExternal(BuildContext c, String? p) async {
  if (p == null || !File(p).existsSync()) { toast(c, 'الملف غير موجود'); return; }
  final r = await OpenFilex.open(p);
  if (r.type != ResultType.done && c.mounted) toast(c, 'تعذر فتح الملف');
}

void insertText(TextEditingController c, String s) {
  final v = c.value, sel = v.selection;
  final st = sel.isValid ? sel.start : v.text.length, en = sel.isValid ? sel.end : v.text.length;
  c.value = TextEditingValue(text: v.text.replaceRange(st, en, s), selection: TextSelection.collapsed(offset: st + s.length));
}

Future<void> addToProject(BuildContext c, Item it) async {
  final s = Store.I;
  if (s.projects.isEmpty) { toast(c, 'أنشئ مشروعًا أولاً من شاشة المشاريع'); return; }
  await showDialog(context: c, builder: (_) => StatefulBuilder(builder: (ctx, set) => AlertDialog(
      backgroundColor: C.panel, title: const Text('إضافة إلى مشروع', style: TextStyle(color: C.white)),
      content: SizedBox(width: double.maxFinite, child: ListView(shrinkWrap: true, children: [
        for (final p in s.projects) CheckboxListTile(value: it.projects.contains(p.id), activeColor: Color(p.color), title: Text(p.name, style: const TextStyle(color: C.white)),
            onChanged: (v) { if (v == true) { it.projects.add(p.id); } else { it.projects.remove(p.id); } s.upsert(it); set(() {}); })])),
      actions: [TextButton(onPressed: () => Navigator.pop(ctx), child: const Text('تم', style: TextStyle(color: C.cyan)))])));
}

Future<Item?> pickItem(BuildContext c, String type, {List<Item>? from}) {
  final l = (from ?? Store.I.items).where((e) => e.type == type).toList();
  if (l.isEmpty) { toast(c, 'لا توجد عناصر من نوع ${typeName(type)}'); return Future.value(null); }
  return showDialog<Item>(context: c, builder: (ctx) => SimpleDialog(backgroundColor: C.panel, title: Text('اختر ${typeName(type)}', style: const TextStyle(color: C.white)),
      children: [for (final e in l) SimpleDialogOption(onPressed: () => Navigator.pop(ctx, e), child: Text(e.title.isEmpty ? '(بدون عنوان)' : e.title, style: const TextStyle(color: C.white)))]));
}

class NeonBox extends StatelessWidget {
  final Widget child; final Color color; final EdgeInsets pad;
  const NeonBox({super.key, required this.child, this.color = C.gold, this.pad = const EdgeInsets.all(14)});
  @override
  Widget build(BuildContext c) => Container(padding: pad, decoration: BoxDecoration(color: al(C.panel, .92), borderRadius: BorderRadius.circular(18),
      border: Border.all(color: al(color, .8), width: 1.4), boxShadow: [BoxShadow(color: al(color, .35), blurRadius: 18, spreadRadius: 1)]), child: child);
}

class NeonButton extends StatefulWidget {
  final Widget child; final VoidCallback? onTap; final Color color; final EdgeInsets pad; final double radius;
  const NeonButton({super.key, required this.child, this.onTap, this.color = C.gold, this.pad = const EdgeInsets.symmetric(horizontal: 16, vertical: 12), this.radius = 14});
  @override
  State<NeonButton> createState() => _NBState();
}
class _NBState extends State<NeonButton> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(vsync: this, duration: const Duration(seconds: 5))..repeat();
  bool _down = false;
  @override
  void dispose() { _c.dispose(); super.dispose(); }
  @override
  Widget build(BuildContext context) => AnimatedBuilder(animation: _c, builder: (_, __) {
        final a = hue(widget.color, _c.value * 70), b = hue(widget.color, _c.value * 70 + 50);
        return GestureDetector(
          onTapDown: (_) => setState(() => _down = true),
          onTapCancel: () => setState(() => _down = false),
          onTapUp: (_) { setState(() => _down = false); widget.onTap?.call(); },
          child: AnimatedScale(scale: _down ? .93 : 1, duration: const Duration(milliseconds: 120), curve: Curves.easeOut,
            child: AnimatedContainer(duration: const Duration(milliseconds: 120), padding: widget.pad,
              decoration: BoxDecoration(borderRadius: BorderRadius.circular(widget.radius), gradient: LinearGradient(colors: [a, b], begin: Alignment.topLeft, end: Alignment.bottomRight),
                  boxShadow: [BoxShadow(color: al(a, _down ? .3 : .6), blurRadius: _down ? 6 : 18, offset: Offset(0, _down ? 1 : 5))]),
              foregroundDecoration: BoxDecoration(borderRadius: BorderRadius.circular(widget.radius), gradient: LinearGradient(begin: Alignment.topCenter, end: Alignment.bottomCenter, colors: [al(Colors.white, .38), Colors.transparent], stops: const [0, .5])),
              child: DefaultTextStyle(style: const TextStyle(color: C.bg, fontWeight: FontWeight.w800, fontSize: 14), child: IconTheme(data: const IconThemeData(color: C.bg, size: 18), child: widget.child)))));
      });
}
Widget nbtn(String l, Color c, VoidCallback f, {IconData? i}) => NeonButton(color: c, onTap: f, pad: const EdgeInsets.symmetric(horizontal: 12, vertical: 9),
    child: Row(mainAxisSize: MainAxisSize.min, children: [if (i != null) ...[Icon(i), const SizedBox(width: 5)], Text(l)]));

class PulseFab extends StatefulWidget {
  final VoidCallback onTap; final IconData icon;
  const PulseFab({super.key, required this.onTap, this.icon = Icons.add_rounded});
  @override
  State<PulseFab> createState() => _PFState();
}
class _PFState extends State<PulseFab> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(vsync: this, duration: const Duration(milliseconds: 1400))..repeat(reverse: true);
  @override
  void dispose() { _c.dispose(); super.dispose(); }
  @override
  Widget build(BuildContext context) => AnimatedBuilder(animation: _c, builder: (_, __) {
        final v = Curves.easeInOut.transform(_c.value), col = hue(C.gold, v * 50);
        return GestureDetector(onTap: widget.onTap, child: Transform.scale(scale: 1 + .08 * v, child: Container(width: 62, height: 62,
            decoration: BoxDecoration(shape: BoxShape.circle, gradient: LinearGradient(colors: [col, hue(C.orange, v * 40)], begin: Alignment.topLeft, end: Alignment.bottomRight),
                boxShadow: [BoxShadow(color: al(col, .6), blurRadius: 18 + 22 * v, spreadRadius: 2 * v)]),
            child: Icon(widget.icon, color: C.bg, size: 34))));
      });
}

class AnimatedBrand extends StatefulWidget {
  const AnimatedBrand({super.key});
  @override
  State<AnimatedBrand> createState() => _ABState();
}
class _ABState extends State<AnimatedBrand> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(vsync: this, duration: const Duration(seconds: 8))..repeat();
  @override
  void dispose() { _c.dispose(); super.dispose(); }
  @override
  Widget build(BuildContext context) => AnimatedBuilder(animation: _c, builder: (_, __) {
        final t = _c.value, p = (t * 2) % 1, txt = t < .5 ? 'جيسي' : 'مطور ميدو';
        double off;
        if (p < .3) { off = 1 - Curves.easeOutCubic.transform(p / .3); } else if (p < .65) { off = 0; } else { off = Curves.easeInCubic.transform((p - .65) / .35); }
        final g = LinearGradient(colors: [C.gold, hue(C.gold, 30 + 30 * sin(t * 6.28 * 2)), C.white, C.gold]);
        return Container(height: 62, margin: const EdgeInsets.fromLTRB(16, 8, 16, 4),
          decoration: BoxDecoration(color: al(C.panel, .9), borderRadius: BorderRadius.circular(18), border: Border.all(color: al(C.gold, .85), width: 1.5),
              boxShadow: [BoxShadow(color: al(C.gold, .45), blurRadius: 20, offset: const Offset(0, -4)), BoxShadow(color: al(C.cyan, .18), blurRadius: 14)]),
          child: ClipRRect(borderRadius: BorderRadius.circular(17), child: Center(child: Transform.translate(offset: Offset(0, off * 56),
              child: Text(txt, style: TextStyle(fontSize: 28, fontWeight: FontWeight.w900, letterSpacing: 1,
                  foreground: Paint()..shader = g.createShader(const Rect.fromLTWH(0, 0, 200, 40)), shadows: [Shadow(color: al(C.gold, .8), blurRadius: 14)]))))));
      });
}

Widget spaceScaffold({required String title, required Widget body, List<Widget>? actions, Widget? fab}) => SpaceBg(child: Scaffold(
    backgroundColor: Colors.transparent,
    appBar: AppBar(backgroundColor: Colors.transparent, elevation: 0, title: Text(title, style: const TextStyle(color: C.gold, fontWeight: FontWeight.w800)), actions: actions),
    body: SafeArea(child: body), floatingActionButton: fab));

class _Star { double x = 0, y = 0, z = 1, ox = 0, oy = 0, vx = 0, vy = 0, drift = 0, tw = 0, spin = 0; Color col = Colors.white; bool grabbed = false; }
class _Dust { double a, r, s; Color c; _Dust(this.a, this.r, this.s, this.c); }
class _Flash { Offset p; double life = 1; _Flash(this.p); }
class _Blob { final double fx, fy, r, ph; final Color c; const _Blob(this.fx, this.fy, this.r, this.ph, this.c); }
class _PlanetDef {
  final double orbitR, orbitSpeed, angle0, sizeF;
  final int colorValue;
  final bool hasRing;
  const _PlanetDef(this.orbitR, this.orbitSpeed, this.angle0, this.sizeF, this.colorValue, this.hasRing);
}

class SpaceBg extends StatefulWidget {
  final Widget child;
  const SpaceBg({super.key, required this.child});
  @override
  State<SpaceBg> createState() => _SpaceBgState();
}
class _SpaceBgState extends State<SpaceBg> with SingleTickerProviderStateMixin {
  final rnd = Random(1);
  final stars = <_Star>[], dust = <_Dust>[], flashes = <_Flash>[], far = <List<double>>[];
  final tick = ValueNotifier<int>(0);
  late final Ticker ticker;
  Duration last = Duration.zero;
  Size size = Size.zero;
  double time = 0, speed = 1, bhSpin = 0, bhSpinV = .7;
  Offset? touch; _Star? grab; bool bhGrab = false; Offset vel = Offset.zero;
  static const cols = [Color(0xFFFFFFFF), Color(0xFFBFD8FF), Color(0xFFFFF1A8), Color(0xFFFFB066), Color(0xFFD9B8FF)];
  static const _planets = <_PlanetDef>[
    _PlanetDef(0.35, 0.08, 0.0, 0.025, 0xFF8B5CF6, false),
    _PlanetDef(0.55, 0.05, 2.1, 0.035, 0xFFF59E0B, true),
    _PlanetDef(0.78, 0.03, 4.5, 0.028, 0xFF10B981, false),
  ];

  Offset get bh => Offset(size.width / 2, size.height * .2);
  double get R => min(size.width, size.height) * .055;
  Offset get sunPos => Offset(size.width * .86, size.height * .14);
  double get sunR => size.shortestSide * .048;

  _Star _spawn(_Star s, bool init) {
    s.x = (rnd.nextDouble() - .5) * 3.2; s.y = (rnd.nextDouble() - .5) * 3.2;
    s.z = init ? .05 + rnd.nextDouble() * 1.45 : 1.45 + rnd.nextDouble() * .1;
    s.ox = s.oy = s.vx = s.vy = 0; s.drift = (rnd.nextDouble() - .5) * .25; s.col = cols[rnd.nextInt(5)]; s.tw = rnd.nextDouble() * 6.28; s.grabbed = false;
    return s;
  }
  Offset proj(_Star s, [double dz = 0]) {
    final z = s.z + dz, f = size.shortestSide * .5;
    return Offset(size.width / 2 + s.x / z * f + s.ox, size.height / 2 + s.y / z * f + s.oy);
  }

  @override
  void initState() {
    super.initState();
    for (var i = 0; i < 320; i++) { stars.add(_spawn(_Star(), true)); }
    for (var i = 0; i < 140; i++) { far.add([rnd.nextDouble(), rnd.nextDouble(), rnd.nextDouble() * 6.28, .3 + rnd.nextDouble() * .7]); }
    for (var i = 0; i < 70; i++) { dust.add(_Dust(rnd.nextDouble() * 6.28, 1.4 + rnd.nextDouble() * 1.9, .6 + rnd.nextDouble(), C.neon[rnd.nextInt(6)])); }
    ticker = createTicker(_step)..start();
  }
  @override
  void dispose() { ticker.dispose(); tick.dispose(); super.dispose(); }

  void _step(Duration d) {
    final dt = ((d - last).inMicroseconds / 1e6).clamp(0.0, .05).toDouble();
    last = d;
    if (size == Size.zero) return;
    time += dt; speed += ((touch != null ? 2.4 : 1) - speed) * min(1.0, dt * 3);
    bhSpin += bhSpinV * dt; bhSpinV += (.7 - bhSpinV) * min(1.0, dt * .8);
    final b = bh, r = R, dm = exp(-dt * 1.2);
    for (final s in stars) {
      if (s.grabbed) {
        if (touch != null) { s.ox = 0; s.oy = 0; final p0 = proj(s); s.ox = touch!.dx - p0.dx; s.oy = touch!.dy - p0.dy; s.spin += vel.dx * .05 * dt * 60 * .05 + dt * 1.5; }
        continue;
      }
      s.z -= dt * .32 * speed; s.y += s.drift * dt;
      var p = proj(s); var d2 = p - b; var dist = max(d2.distance, .001);
      if (dist < r * 7) {
        final a = min(2200.0, 6000 * r * r / (dist * dist)), tn = Offset(-d2.dy, d2.dx) / dist;
        s.vx += (-d2.dx / dist * a + tn.dx * a * .9) * dt; s.vy += (-d2.dy / dist * a + tn.dy * a * .9) * dt;
      }
      if (touch != null) {
        final td = touch! - p, tdist = td.distance;
        if (tdist < 220 && tdist > 1) {
          final a = 1400 * (1 - tdist / 220), tn = Offset(-td.dy, td.dx) / tdist;
          s.vx += (td.dx / tdist * a + tn.dx * a * 1.1) * dt; s.vy += (td.dy / tdist * a + tn.dy * a * 1.1) * dt;
        }
      }
      s.vx *= dm; s.vy *= dm; s.ox += s.vx * dt; s.oy += s.vy * dt;
      p = proj(s); d2 = p - b; dist = max(d2.distance, .001);
      if (dist < r * 1.05) {
        flashes.add(_Flash(b + d2 / dist * r));
        if (rnd.nextDouble() < .12) {
          final t = Offset(-d2.dy, d2.dx) / dist;
          s.ox += d2.dx / dist * r * .7; s.oy += d2.dy / dist * r * .7; s.vx = t.dx * 1800; s.vy = t.dy * 1800;
        } else { _spawn(s, false); }
        continue;
      }
      if (s.z < .04 || p.dx < -60 || p.dx > size.width + 60 || p.dy < -60 || p.dy > size.height + 60) _spawn(s, false);
    }
    for (final f in flashes) { f.life -= dt * 3; }
    flashes.removeWhere((f) => f.life <= 0);
    for (final d in dust) { d.a += d.s * dt * (1.6 / d.r) * 2; }
    tick.value++;
  }

  @override
  Widget build(BuildContext context) => LayoutBuilder(builder: (c, box) {
        size = Size(box.maxWidth, box.maxHeight);
        return Listener(
          behavior: HitTestBehavior.translucent,
          onPointerDown: (e) {
            touch = e.localPosition; vel = Offset.zero; grab = null; bhGrab = false;
            double best = 44;
            for (final s in stars) { final dd = (proj(s) - touch!).distance; if (dd < best) { best = dd; grab = s; } }
            if (grab != null) { grab!.grabbed = true; } else if ((touch! - bh).distance < R * 2.4) { bhGrab = true; }
          },
          onPointerMove: (e) {
            touch = e.localPosition; vel = Offset.lerp(vel, e.delta * 60, .4)!;
            if (bhGrab) bhSpinV = (bhSpinV + e.delta.dx * .04).clamp(-12.0, 12.0).toDouble();
          },
          onPointerUp: (e) => _release(),
          onPointerCancel: (e) => _release(),
          child: Stack(fit: StackFit.expand, children: [RepaintBoundary(child: CustomPaint(painter: _SpacePainter(this), size: Size.infinite)), widget.child]));
      });
  void _release() {
    if (grab != null) { grab!.grabbed = false; grab!.vx = vel.dx; grab!.vy = vel.dy; }
    grab = null; bhGrab = false; touch = null;
  }
}

class _SpacePainter extends CustomPainter {
  final _SpaceBgState s;
  _SpacePainter(this.s) : super(repaint: s.tick);
  static const blobs = [_Blob(.2, .25, 260, 0, C.purple), _Blob(.8, .2, 240, 1.3, C.cyan), _Blob(.5, .55, 300, 2.6, C.gold), _Blob(.15, .75, 250, 3.9, C.red), _Blob(.85, .8, 280, 5.1, Color(0xFF2B5BFF)), _Blob(.55, .12, 200, 4.4, C.purple)];

  @override
  void paint(Canvas canvas, Size size) {
    canvas.drawRect(Offset.zero & size, Paint()..color = C.bg);
    for (final b in blobs) {
      final a = s.time * .12 + b.ph, c = Offset(size.width * b.fx + cos(a) * 40, size.height * b.fy + sin(a * .8) * 40);
      final br = .75 + .25 * sin(s.time * .5 + b.ph * 2), rad = b.r * (.9 + .1 * br) * size.width / 400;
      canvas.drawCircle(c, rad, Paint()..shader = RadialGradient(colors: [al(b.c, .30 * br), al(b.c, .10 * br), Colors.transparent], stops: const [0, .5, 1]).createShader(Rect.fromCircle(center: c, radius: rad)));
    }
    final fp = Paint();
    for (final f in s.far) { fp.color = al(Colors.white, (.15 + .35 * (.5 + .5 * sin(s.time * 1.5 + f[2]))) * f[3]); canvas.drawCircle(Offset(f[0] * size.width, f[1] * size.height), .5 + f[3] * .8, fp); }

    _paintSun(canvas, size);
    _paintPlanets(canvas, size);

    final b = s.bh, r = s.R, sp = Paint(), glow = Paint();
    for (final st in s.stars) {
      if (st.grabbed) continue;
      var p = s.proj(st); final d = p - b, dist = max(d.distance, .001);
      if (dist < r * 3.4 && dist > r) p = b + d / dist * (dist + (r * 3.4 - dist) * .35);
      final near = 1 - (st.z / 1.5).clamp(0.0, 1.0).toDouble(), rad = .5 + near * 3.2, tw = .75 + .25 * sin(s.time * 4 + st.tw);
      final col = al(st.col, (.25 + .75 * near) * tw);
      if (st.z < .4) { sp..style = PaintingStyle.stroke..strokeWidth = rad * .9..strokeCap = StrokeCap.round..color = col; canvas.drawLine(s.proj(st, .07), p, sp); }
      glow.color = al(st.col, .18 * near * tw); canvas.drawCircle(p, rad * 3, glow);
      sp..style = PaintingStyle.fill..color = col; canvas.drawCircle(p, rad, sp);
    }
    final cr = cos(-.25), sr = sin(-.25), dp = Paint();
    for (final d in s.dust) { final x = cos(d.a) * d.r * r, y = sin(d.a) * d.r * r * .28; dp.color = al(d.c, .8); canvas.drawCircle(b + Offset(x * cr - y * sr, x * sr + y * cr), 1.3, dp); }
    canvas.save(); canvas.translate(b.dx, b.dy); canvas.rotate(-.25); canvas.scale(1, .28);
    for (var i = 0; i < 5; i++) {
      final rr = r * (1.6 + i * .5);
      canvas.drawCircle(Offset.zero, rr, Paint()..style = PaintingStyle.stroke..strokeWidth = r * (.5 - i * .05)..maskFilter = const MaskFilter.blur(BlurStyle.normal, 2)
        ..shader = SweepGradient(colors: [al(C.gold, .95), al(C.cyan, .7), al(C.white, .9), al(C.purple, .7), al(C.red, .8), al(C.gold, .95)], transform: GradientRotation(s.bhSpin * (1 - i * .12))).createShader(Rect.fromCircle(center: Offset.zero, radius: rr)));
    }
    canvas.restore();
    canvas.drawCircle(b, r * 1.35, Paint()..shader = RadialGradient(colors: [Colors.transparent, Colors.transparent, al(C.gold, .55), Colors.transparent], stops: const [0, .7, .78, 1]).createShader(Rect.fromCircle(center: b, radius: r * 1.35)));
    canvas.drawCircle(b, r, Paint()..color = Colors.black);
    canvas.drawCircle(b, r * 1.02, Paint()..style = PaintingStyle.stroke..strokeWidth = 2..color = al(C.gold, .9)..maskFilter = const MaskFilter.blur(BlurStyle.normal, 3));
    final fl = Paint();
    for (final f in s.flashes) { fl.color = al(Colors.white, f.life); canvas.drawCircle(f.p, 6 * f.life, fl); }
    final g = s.grab;
    if (g != null && g.grabbed && s.touch != null) {
      final c = s.touch!; const rr = 26.0;
      canvas.drawCircle(c, rr * 1.8, Paint()..color = al(g.col, .25)..maskFilter = const MaskFilter.blur(BlurStyle.normal, 12));
      canvas.drawCircle(c, rr, Paint()..shader = RadialGradient(center: const Alignment(-.4, -.4), radius: 1, colors: [C.white, g.col, const Color(0xFF111122)]).createShader(Rect.fromCircle(center: c, radius: rr)));
      canvas.save(); canvas.translate(c.dx, c.dy); canvas.rotate(g.spin);
      canvas.clipPath(Path()..addOval(Rect.fromCircle(center: Offset.zero, radius: rr)));
      final st = Paint()..color = al(Colors.white, .25);
      for (var k = -2; k <= 2; k++) { canvas.drawRect(Rect.fromLTWH(-rr, k * 9.0 - 2, rr * 2, 4), st); }
      canvas.restore();
      canvas.drawOval(Rect.fromCenter(center: c, width: rr * 3.2, height: rr * .8), Paint()..style = PaintingStyle.stroke..strokeWidth = 2..color = al(C.gold, .8));
    }
  }

  void _paintSun(Canvas canvas, Size size) {
    final sx = s.sunPos.dx, sy = s.sunPos.dy, r = s.sunR;
    canvas.drawCircle(Offset(sx, sy), r * 4, Paint()
      ..shader = RadialGradient(colors: [al(const Color(0xFFFFE066), .35), al(C.orange, .15), al(C.red, .05), Colors.transparent], stops: const [0, .35, .65, 1]).createShader(Rect.fromCircle(center: Offset(sx, sy), radius: r * 4)));
    for (var i = 0; i < 32; i++) {
      final angle = (i / 32) * 2 * pi + s.time * .4;
      final len = r * (1.4 + .5 * sin(s.time * 2.5 + i * .5));
      final p1 = Offset(sx + cos(angle) * r * 1.05, sy + sin(angle) * r * 1.05);
      final p2 = Offset(sx + cos(angle) * len, sy + sin(angle) * len);
      canvas.drawLine(p1, p2, Paint()..color = al(const Color(0xFFFFD060), .55)..strokeWidth = 2.2..strokeCap = StrokeCap.round..maskFilter = const MaskFilter.blur(BlurStyle.normal, 2));
    }
    for (var i = 0; i < 6; i++) {
      final angle = s.time * .7 + i * (2 * pi / 6);
      final fx = sx + cos(angle) * r * 1.3, fy = sy + sin(angle) * r * 1.3;
      canvas.drawArc(Rect.fromCircle(center: Offset(fx, fy), radius: r * .45), angle, pi * .9, false,
          Paint()..color = al(C.orange, .65)..style = PaintingStyle.stroke..strokeWidth = 2.5..maskFilter = const MaskFilter.blur(BlurStyle.normal, 5));
    }
    canvas.drawCircle(Offset(sx, sy), r, Paint()..shader = RadialGradient(colors: [const Color(0xFFFFF8D0), const Color(0xFFFFD24A), C.orange], stops: const [0, .55, 1]).createShader(Rect.fromCircle(center: Offset(sx, sy), radius: r)));
    canvas.drawCircle(Offset(sx, sy), r * .4, Paint()..color = const Color(0xFFFFFDE8)..maskFilter = const MaskFilter.blur(BlurStyle.normal, 6));
  }

  void _paintPlanets(Canvas canvas, Size size) {
    final cx = size.width / 2, cy = size.height / 2, short = size.shortestSide;
    for (final p in _SpaceBgState._planets) {
      final color = Color(p.colorValue);
      final angle = s.time * p.orbitSpeed + p.angle0;
      final px = cx + cos(angle) * p.orbitR * short, py = cy + sin(angle) * p.orbitR * short * .35;
      final r = short * p.sizeF;
      canvas.drawCircle(Offset(px, py), r * 2.2, Paint()..shader = RadialGradient(colors: [al(color, .35), al(color, .05), Colors.transparent], stops: const [0, .5, 1]).createShader(Rect.fromCircle(center: Offset(px, py), radius: r * 2.2)));
      if (p.hasRing) {
        canvas.save(); canvas.translate(px, py); canvas.rotate(.3);
        canvas.drawOval(Rect.fromCenter(center: Offset.zero, width: r * 3.4, height: r * 1.0),
            Paint()..color = al(const Color(0xFFFCD34D), .55)..style = PaintingStyle.stroke..strokeWidth = 3..maskFilter = const MaskFilter.blur(BlurStyle.normal, 1.5));
        canvas.restore();
      }
      canvas.drawCircle(Offset(px, py), r, Paint()..shader = RadialGradient(center: const Alignment(-.4, -.4), radius: 1.3,
          colors: [Color.lerp(color, Colors.white, .4)!, color, Color.lerp(color, Colors.black, .5)!], stops: const [0, .5, 1]).createShader(Rect.fromCircle(center: Offset(px, py), radius: r)));
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter o) => true;
}

class _P { Offset p, v; Color c; double life, max; _P(this.p, this.v, this.c, this.life) : max = life; }
class _PP extends CustomPainter {
  final List<_P> ps; _PP(this.ps);
  @override
  void paint(Canvas c, Size s) { final p = Paint(); for (final q in ps) { final k = q.life / q.max; p.color = al(q.c, k); c.drawCircle(q.p, 2 + 3 * k, p); } }
  @override
  bool shouldRepaint(covariant CustomPainter o) => true;
}

class NeonKeyboard extends StatefulWidget {
  final TextEditingController controller; final VoidCallback? onChanged, onEnter;
  const NeonKeyboard({super.key, required this.controller, this.onChanged, this.onEnter});
  @override
  State<NeonKeyboard> createState() => _NKState();
}
class _NKState extends State<NeonKeyboard> with SingleTickerProviderStateMixin {
  String mode = 'ar';
  late final Ticker tk;
  Duration last = Duration.zero;
  double t = 0, burstT = -100, seed = 0;
  final rnd = Random(), ps = <_P>[], box = GlobalKey();
  static const nums = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0'];

  List<List<String>> get rows => mode == 'ar'
      ? [nums, 'ضصثقفغعهخحجد'.split(''), 'شسيبلاتنمكط'.split(''), 'ئءؤرىةوزظذ'.split('')]
      : mode == 'en'
          ? [nums, 'qwertyuiop'.split(''), 'asdfghjkl'.split(''), 'zxcvbnm'.split('')]
          : ['!@#\$%^&*()'.split(''), '-_=+[]{}|;'.split(''), ':\'",.<>/?~؟،'.split(''), '٠١٢٣٤٥٦٧٨٩'.split('')];

  @override
  void initState() {
    super.initState();
    tk = createTicker((d) {
      final dt = ((d - last).inMicroseconds / 1e6).clamp(0.0, .05).toDouble();
      last = d; t = d.inMicroseconds / 1e6;
      for (final p in ps) { p.p += p.v * dt; p.v *= .96; p.life -= dt; }
      ps.removeWhere((p) => p.life <= 0);
      if (mounted) setState(() {});
    })..start();
  }
  @override
  void dispose() { tk.dispose(); super.dispose(); }

  void _burst(Offset g) {
    final rb = box.currentContext?.findRenderObject() as RenderBox?;
    if (rb == null) return;
    final l = rb.globalToLocal(g), sz = rb.size;
    for (var i = 0; i < 28; i++) { ps.add(_P(l, Offset.fromDirection(rnd.nextDouble() * 6.283, 80 + rnd.nextDouble() * 360), C.neon[rnd.nextInt(6)], .6 + rnd.nextDouble() * .6)); }
    for (var i = 0; i < 40; i++) { ps.add(_P(Offset(rnd.nextDouble() * sz.width, rnd.nextDouble() * sz.height), Offset.fromDirection(rnd.nextDouble() * 6.283, 40 + rnd.nextDouble() * 160), C.neon[rnd.nextInt(6)], .8 + rnd.nextDouble() * .8)); }
    burstT = t; seed = rnd.nextDouble();
  }
  double _delay(String id) => .35 + ((id.hashCode.abs() * .618 + seed) % 1) * 1.4;

  void _press(String k, Offset g) {
    HapticFeedback.selectionClick();
    final c = widget.controller;
    if (k == 'MODE') { mode = mode == 'ar' ? 'en' : mode == 'en' ? 'sym' : 'ar'; }
    else if (k == '⌫') {
      final v = c.value, s = v.selection;
      if (s.isValid && s.start != s.end) { insertText(c, ''); }
      else if (s.isValid && s.start > 0) { c.value = TextEditingValue(text: v.text.replaceRange(s.start - 1, s.start, ''), selection: TextSelection.collapsed(offset: s.start - 1)); }
    }
    else if (k == '⏎') { if (widget.onEnter != null) { widget.onEnter!(); } else { insertText(c, '\n'); } }
    else if (k == '␣') { insertText(c, ' '); }
    else { insertText(c, k); }
    widget.onChanged?.call();
    _burst(g);
  }

  Widget _key(String id, String label, String k, {int flex = 1, Color? base}) {
    final col = base ?? C.neon[id.hashCode.abs() % 6];
    final b = ((t - burstT - _delay(id)) / .45).clamp(0.0, 1.0).toDouble();
    final live = hue(col, (t * 40 + id.hashCode.abs() % 60) % 360), c = Color.lerp(const Color(0xFF101830), live, b)!;
    return Expanded(flex: flex, child: Padding(padding: const EdgeInsets.all(2.5), child: GestureDetector(
        onTapDown: (d) => _press(k, d.globalPosition),
        child: Container(height: 44, alignment: Alignment.center,
            decoration: BoxDecoration(borderRadius: BorderRadius.circular(10), gradient: LinearGradient(colors: [c, Color.lerp(c, Colors.black, .35)!], begin: Alignment.topCenter, end: Alignment.bottomCenter),
                boxShadow: [BoxShadow(color: al(c, .5 * b), blurRadius: 8)]),
            child: Text(label, style: TextStyle(color: Color.lerp(C.white, C.bg, b), fontSize: 17, fontWeight: FontWeight.w800))))));
  }

  @override
  Widget build(BuildContext context) {
    final rs = rows;
    return Container(key: box, padding: const EdgeInsets.fromLTRB(4, 6, 4, 10),
      decoration: BoxDecoration(gradient: LinearGradient(colors: [al(C.panel, .97), al(C.bg, .98)], begin: Alignment.topCenter, end: Alignment.bottomCenter), border: Border(top: BorderSide(color: al(C.gold, .6)))),
      child: Stack(children: [
        Directionality(textDirection: mode == 'ar' ? TextDirection.rtl : TextDirection.ltr, child: Column(mainAxisSize: MainAxisSize.min, children: [
          for (var r = 0; r < rs.length; r++) Row(children: [for (var c = 0; c < rs[r].length; c++) _key('$mode$r:$c', rs[r][c], rs[r][c])]),
          Row(children: [
            _key('m', mode == 'ar' ? 'EN' : mode == 'en' ? '#+=' : 'ع', 'MODE', flex: 2, base: C.cyan),
            _key('sp', '␣', '␣', flex: 5, base: C.purple),
            _key('bk', '⌫', '⌫', flex: 2, base: C.red),
            _key('en', '⏎', '⏎', flex: 2, base: C.green),
          ]),
        ])),
        Positioned.fill(child: IgnorePointer(child: CustomPaint(painter: _PP(ps)))),
      ]));
  }
}
<<<END>>>
<<<FILE:media.dart>>>
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'dart:math';
import 'dart:typed_data';
import 'dart:ui' as ui;
import 'package:audioplayers/audioplayers.dart';
import 'package:file_picker/file_picker.dart';
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_tts/flutter_tts.dart';
import 'package:image/image.dart' as img;
import 'package:record/record.dart';
import 'package:speech_to_text/speech_to_text.dart';
import 'package:video_player/video_player.dart';
import 'core.dart';

// ───────────── TTS + بحث صوتي ─────────────
class Speaker {
  static final t = FlutterTts();
  static Future<void> speak(String text, String lang, double rate, double pitch, {String? voice}) async {
    await t.setLanguage(lang);
    await t.setSpeechRate(rate);
    await t.setPitch(pitch);
    if (voice != null) {
      try { await t.setVoice({'name': voice, 'locale': lang}); } catch (_) {}
    }
    await t.speak(text);
  }
  static Future<void> stop() => t.stop();
  static Future<List<Map<String, String>>> voices() async {
    try {
      final raw = await t.getVoices;
      if (raw is List) {
        return raw.map((e) {
          final m = e as Map;
          return {'name': '${m['name'] ?? ''}', 'locale': '${m['locale'] ?? ''}'};
        }).toList();
      }
    } catch (_) {}
    return [];
  }
}

class TtsSheet extends StatefulWidget {
  final String text;
  const TtsSheet({super.key, required this.text});
  @override
  State<TtsSheet> createState() => _TtsSheetState();
}
class _TtsSheetState extends State<TtsSheet> {
  String lang = 'en-US';
  double rate = .5, pitch = 1;
  String? voice;
  List<Map<String, String>> voices = [];
  @override
  void initState() {
    super.initState();
    lang = RegExp(r'[\u0600-\u06FF]').hasMatch(widget.text) ? 'ar-SA' : 'en-US';
    _loadVoices();
  }
  Future<void> _loadVoices() async {
    final v = await Speaker.voices();
    if (!mounted) return;
    setState(() => voices = v.where((e) => (e['locale'] ?? '').startsWith(lang.split('-')[0])).toList());
  }
  @override
  Widget build(BuildContext context) => Padding(
        padding: const EdgeInsets.all(12),
        child: NeonBox(
          color: C.cyan,
          child: SingleChildScrollView(
            child: Column(mainAxisSize: MainAxisSize.min, children: [
              const Text('قارئ النصوص', style: TextStyle(color: C.gold, fontSize: 18, fontWeight: FontWeight.w800)),
              const SizedBox(height: 10),
              Wrap(spacing: 8, children: [
                for (final l in [['العربية', 'ar-SA'], ['English', 'en-US']])
                  ChoiceChip(
                    label: Text(l[0], style: const TextStyle(color: C.white)),
                    selected: lang == l[1],
                    onSelected: (_) { setState(() { lang = l[1]; voice = null; }); _loadVoices(); },
                  ),
              ]),
              Row(children: [const Text('السرعة', style: TextStyle(color: C.white)), Expanded(child: Slider(value: rate, min: .1, max: 1, onChanged: (v) => setState(() => rate = v)))]),
              Row(children: [const Text('النبرة', style: TextStyle(color: C.white)), Expanded(child: Slider(value: pitch, min: .5, max: 2, onChanged: (v) => setState(() => pitch = v)))]),
              if (voices.isNotEmpty) ...[
                const SizedBox(height: 8),
                const Text('اختر الصوت', style: TextStyle(color: C.gold, fontWeight: FontWeight.bold)),
                const SizedBox(height: 4),
                SizedBox(
                  height: 40,
                  child: ListView(scrollDirection: Axis.horizontal, children: [
                    for (final v in voices)
                      Padding(
                        padding: const EdgeInsets.only(left: 6),
                        child: ChoiceChip(
                          label: Text(v['name'] ?? '', style: const TextStyle(fontSize: 11, color: C.white)),
                          selected: voice == v['name'],
                          onSelected: (_) => setState(() => voice = v['name']),
                        ),
                      ),
                  ]),
                ),
              ],
              const SizedBox(height: 10),
              Row(mainAxisAlignment: MainAxisAlignment.center, children: [
                nbtn('تشغيل', C.green, () => Speaker.speak(widget.text, lang, rate, pitch, voice: voice), i: Icons.play_arrow_rounded),
                const SizedBox(width: 10),
                nbtn('إيقاف', C.red, Speaker.stop, i: Icons.stop_rounded),
              ]),
            ]),
          ),
        ),
      );
}

void ttsSheet(BuildContext c, String text) {
  showModalBottomSheet(context: c, backgroundColor: Colors.transparent, builder: (_) => TtsSheet(text: text));
}

class MicBtn extends StatefulWidget {
  final void Function(String) onText; final bool live; final String locale;
  const MicBtn({super.key, required this.onText, this.live = false, this.locale = 'ar_EG'});
  @override
  State<MicBtn> createState() => _MicState();
}
class _MicState extends State<MicBtn> {
  static final stt = SpeechToText();
  bool on = false;
  Future<void> _tg() async {
    if (on) { await stt.stop(); setState(() => on = false); return; }
    final ok = await stt.initialize(onStatus: (s) { if ((s == 'done' || s == 'notListening') && mounted) setState(() => on = false); }, onError: (e) { if (mounted) setState(() => on = false); });
    if (!ok) { if (mounted) toast(context, 'التعرف الصوتي غير متاح'); return; }
    setState(() => on = true);
    stt.listen(localeId: widget.locale, onResult: (r) { if (widget.live || r.finalResult) widget.onText(r.recognizedWords); });
  }
  @override
  Widget build(BuildContext c) => IconButton(icon: Icon(on ? Icons.mic_rounded : Icons.mic_none_rounded, color: on ? C.red : C.cyan), onPressed: _tg);
}

class WavePainter extends CustomPainter {
  final List<double> v; final double t;
  WavePainter(this.v, this.t);
  @override
  void paint(Canvas c, Size s) {
    final w = s.width / v.length, p = Paint();
    for (var i = 0; i < v.length; i++) {
      p.color = hue(C.neon[i % 6], (t * 90) % 360);
      final h = max(4.0, v[i] * s.height);
      c.drawRRect(RRect.fromRectAndRadius(Rect.fromCenter(center: Offset(w * i + w / 2, s.height / 2), width: w * .6, height: h), Radius.circular(w)), p);
    }
  }
  @override
  bool shouldRepaint(covariant CustomPainter o) => true;
}

String _fmt(Duration d) => '${d.inMinutes.remainder(60).toString().padLeft(2, '0')}:${d.inSeconds.remainder(60).toString().padLeft(2, '0')}';

// ───────────── استوديو الصور ─────────────
Uint8List renderImg(Map m) {
  var im = img.decodeImage(m['b'] as Uint8List)!;
  final rot = m['rot'] as int;
  if (rot != 0) im = img.copyRotate(im, angle: rot);
  if (m['fh'] == true) im = img.flipHorizontal(im);
  if (m['fv'] == true) im = img.flipVertical(im);
  if (m['trim'] == true) im = img.trim(im, mode: img.TrimMode.topLeftColor);
  final cr = m['crop'] as List<double>;
  if (cr.any((e) => e > 0)) {
    final x = (im.width * cr[0]).round(), y = (im.height * cr[2]).round();
    final w = max(8, im.width - x - (im.width * cr[1]).round()), h = max(8, im.height - y - (im.height * cr[3]).round());
    im = img.copyCrop(im, x: x, y: y, width: w, height: h);
  }
  final shape = m['shape'] as String;
  img.Image center(img.Image i, double ratio) {
    var w = i.width, h = (w / ratio).round();
    if (h > i.height) { h = i.height; w = (h * ratio).round(); }
    return img.copyCrop(i, x: (i.width - w) ~/ 2, y: (i.height - h) ~/ 2, width: w, height: h);
  }
  if (shape == 'sq') { im = center(im, 1); }
  else if (shape == 'circ') { im = img.copyCropCircle(center(im, 1)); }
  else if (shape == '169') { im = center(im, 16 / 9); }
  else if (shape == '916') { im = center(im, 9 / 16); }
  final br = (m['br'] as double);
  if (br != 1.0) im = img.adjustColor(im, brightness: br);
  if (m['gray'] == true) im = img.grayscale(im);
  return Uint8List.fromList(shape == 'circ' ? img.encodePng(im) : img.encodeJpg(im, quality: 92));
}

List<Uint8List> kenFrames(Uint8List b) {
  var im = img.decodeImage(b)!;
  im = img.copyResize(im, width: min(im.width, 480));
  final out = <Uint8List>[];
  for (var i = 0; i < 16; i++) {
    final z = 1 + .15 * (.5 - .5 * cos(2 * pi * i / 16)), cw = (im.width / z).round(), ch = (im.height / z).round();
    var f = img.copyCrop(im, x: (im.width - cw) ~/ 2, y: (im.height - ch) ~/ 2, width: cw, height: ch);
    f = img.copyResize(f, width: im.width, height: im.height);
    out.add(Uint8List.fromList(img.encodeJpg(f, quality: 80)));
  }
  return out;
}

class ImageScreen extends StatefulWidget {
  final Item item;
  const ImageScreen(this.item, {super.key});
  @override
  State<ImageScreen> createState() => _ImgState();
}
class _ImgState extends State<ImageScreen> {
  Uint8List? src, view; bool busy = true, fh = false, fv = false, trim = false, gray = false;
  int rot = 0, w = 0, h = 0, fi = 0; double br = 1; String shape = 'orig'; List<double> crop = [0, 0, 0, 0];
  Timer? anim; List<Uint8List>? frames;

  @override
  void initState() { super.initState(); _load(); }
  @override
  void dispose() { anim?.cancel(); super.dispose(); }
  Future<void> _load() async { src = await File(widget.item.path!).readAsBytes(); await _render(); }
  Future<void> _render() async {
    setState(() => busy = true);
    try {
      final out = await compute(renderImg, {'b': src, 'rot': rot, 'fh': fh, 'fv': fv, 'trim': trim, 'crop': List<double>.from(crop), 'shape': shape, 'br': br, 'gray': gray});
      final f = (await (await ui.instantiateImageCodec(out)).getNextFrame()).image;
      if (!mounted) return;
      setState(() { view = out; w = f.width; h = f.height; busy = false; });
    } catch (e) { if (mounted) { setState(() => busy = false); toast(context, 'تعذر تطبيق التعديل'); } }
  }
  void _set(VoidCallback f) { anim?.cancel(); anim = null; frames = null; f(); _render(); }
  void _reset() => _set(() { rot = 0; fh = fv = trim = gray = false; br = 1; shape = 'orig'; crop = [0, 0, 0, 0]; });

  Future<void> _save() async {
    if (view == null) return;
    final it = widget.item, np = await Store.I.newPath(shape == 'circ' ? 'png' : 'jpg');
    await File(np).writeAsBytes(view!, flush: true);
    final th = await makeThumb(np);
    for (final o in [it.path, it.thumb]) { if (o != null) { try { await File(o).delete(); } catch (_) {} } }
    it.path = np; it.thumb = th; src = view;
    rot = 0; fh = fv = trim = gray = false; br = 1; shape = 'orig'; crop = [0, 0, 0, 0];
    final ok = await Store.I.upsert(it);
    if (mounted) toast(context, ok ? 'تم حفظ التعديلات' : 'فشل الحفظ');
  }
  Future<void> _anim() async {
    if (anim != null) { anim!.cancel(); setState(() { anim = null; frames = null; }); return; }
    setState(() => busy = true);
    final f = await compute(kenFrames, view!);
    if (!mounted) return;
    setState(() { frames = f; busy = false; });
    anim = Timer.periodic(const Duration(milliseconds: 90), (_) { if (mounted) setState(() => fi = (fi + 1) % f.length); });
  }
  void _cropDialog() => showDialog(context: context, builder: (_) => StatefulBuilder(builder: (ctx, set) => AlertDialog(backgroundColor: C.panel, title: const Text('قص يدوي', style: TextStyle(color: C.white)),
      content: Column(mainAxisSize: MainAxisSize.min, children: [for (final e in [['يسار', 0], ['يمين', 1], ['أعلى', 2], ['أسفل', 3]]) Row(children: [SizedBox(width: 44, child: Text(e[0] as String, style: const TextStyle(color: C.white))),
        Expanded(child: Slider(value: crop[e[1] as int], max: .45, onChanged: (v) => set(() => crop[e[1] as int] = v)))])]),
      actions: [TextButton(onPressed: () { Navigator.pop(ctx); _set(() {}); }, child: const Text('تطبيق', style: TextStyle(color: C.green)))])));

  @override
  Widget build(BuildContext context) => spaceScaffold(title: widget.item.title.isEmpty ? 'استوديو الصور' : widget.item.title,
    actions: [IconButton(icon: const Icon(Icons.create_new_folder_rounded, color: C.gold), onPressed: () => addToProject(context, widget.item))],
    body: Column(children: [
      Expanded(child: Stack(alignment: Alignment.center, children: [
        if (view != null) InteractiveViewer(child: Image.memory(frames != null ? frames![fi] : view!, gaplessPlayback: true)),
        if (busy) const CircularProgressIndicator(color: C.gold)])),
      Padding(padding: const EdgeInsets.all(6), child: Text('$w×$h px  •  ${((view?.length ?? 0) / 1024).toStringAsFixed(1)} KB  •  ${frames != null ? 'تشغيل الحركة' : 'ثابتة'}', style: const TextStyle(color: C.cyan))),
      Row(children: [const SizedBox(width: 12), const Icon(Icons.brightness_6_rounded, color: C.gold), Expanded(child: Slider(value: br, min: .5, max: 1.5, onChanged: (v) => setState(() => br = v), onChangeEnd: (_) => _set(() {})))]),
      SizedBox(height: 150, child: SingleChildScrollView(padding: const EdgeInsets.all(8), child: Wrap(spacing: 8, runSpacing: 8, children: [
        nbtn('90°', C.cyan, () => _set(() => rot += 90), i: Icons.rotate_right_rounded),
        nbtn('-90°', C.cyan, () => _set(() => rot -= 90), i: Icons.rotate_left_rounded),
        nbtn('قلب أفقي', C.purple, () => _set(() => fh = !fh), i: Icons.flip_rounded),
        nbtn('قلب رأسي', C.purple, () => _set(() => fv = !fv), i: Icons.flip_camera_android_rounded),
        nbtn('قص تلقائي', C.green, () => _set(() => trim = true), i: Icons.auto_fix_high_rounded),
        nbtn('قص يدوي', C.green, _cropDialog, i: Icons.crop_rounded),
        nbtn('مربع', C.orange, () => _set(() => shape = 'sq')), nbtn('دائرة', C.orange, () => _set(() => shape = 'circ')),
        nbtn('16:9', C.orange, () => _set(() => shape = '169')), nbtn('9:16', C.orange, () => _set(() => shape = '916')),
        nbtn('رمادي', C.white, () => _set(() => gray = !gray), i: Icons.filter_b_and_w_rounded),
        nbtn(anim == null ? 'تحريك' : 'إيقاف الحركة', C.gold, _anim, i: Icons.animation_rounded),
        nbtn('إعادة تعيين', C.red, _reset, i: Icons.restart_alt_rounded),
        nbtn('حفظ', C.gold, _save, i: Icons.save_rounded)])))]));
}

// ───────────── التسجيل الصوتي ─────────────
class RecordScreen extends StatefulWidget {
  const RecordScreen({super.key});
  @override
  State<RecordScreen> createState() => _RecState();
}
class _RecState extends State<RecordScreen> with SingleTickerProviderStateMixin {
  final rec = AudioRecorder();
  String st = 'idle', path = ''; int ms = 0; Timer? tm; final amps = List<double>.filled(32, .05);
  late final AnimationController ac = AnimationController(vsync: this, duration: const Duration(seconds: 4))..repeat();

  @override
  void dispose() { tm?.cancel(); ac.dispose(); rec.dispose(); super.dispose(); }
  Future<void> _start() async {
    if (!await rec.hasPermission()) { if (mounted) toast(context, 'صلاحية الميكروفون مرفوضة'); return; }
    path = await Store.I.newPath('m4a');
    await rec.start(const RecordConfig(), path: path);
    setState(() { st = 'rec'; ms = 0; });
    tm = Timer.periodic(const Duration(milliseconds: 100), (_) async {
      if (st != 'rec') return;
      final a = await rec.getAmplitude();
      amps.removeAt(0); amps.add(((a.current + 50) / 50).clamp(.05, 1.0).toDouble());
      if (mounted) setState(() => ms += 100);
    });
  }
  Future<void> _pause() async { if (st == 'rec') { await rec.pause(); setState(() => st = 'pause'); } else { await rec.resume(); setState(() => st = 'rec'); } }
  Future<void> _stop({bool project = false}) async {
    tm?.cancel();
    final p = await rec.stop();
    if (p == null) return;
    final n = DateTime.now();
    final it = Item(id: uid(), type: 'audio', title: 'تسجيل ${n.year}/${n.month}/${n.day} ${n.hour}:${n.minute.toString().padLeft(2, '0')}', path: p);
    await Store.I.upsert(it);
    if (project && mounted) await addToProject(context, it);
    if (mounted) { toast(context, 'تم حفظ التسجيل'); Navigator.pop(context); }
  }
  @override
  Widget build(BuildContext context) => spaceScaffold(title: 'تسجيل صوتي', body: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
    Text(_fmt(Duration(milliseconds: ms)), style: const TextStyle(fontSize: 54, color: C.gold, fontWeight: FontWeight.w900)),
    const SizedBox(height: 24),
    SizedBox(height: 120, child: AnimatedBuilder(animation: ac, builder: (_, __) => CustomPaint(size: Size.infinite, painter: WavePainter(amps, ac.value * 4)))),
    const SizedBox(height: 30),
    Wrap(spacing: 10, runSpacing: 10, alignment: WrapAlignment.center, children: [
      if (st == 'idle') nbtn('ابدأ التسجيل', C.red, _start, i: Icons.fiber_manual_record_rounded),
      if (st != 'idle') nbtn(st == 'rec' ? 'إيقاف مؤقت' : 'استئناف', C.orange, _pause, i: st == 'rec' ? Icons.pause_rounded : Icons.play_arrow_rounded),
      if (st != 'idle') nbtn('حفظ', C.green, _stop, i: Icons.save_rounded),
      if (st != 'idle') nbtn('حفظ وربط بمشروع', C.cyan, () => _stop(project: true), i: Icons.create_new_folder_rounded)])]));
}

// ───────────── مشغل الصوت ─────────────
class AudioScreen extends StatefulWidget {
  final Item item;
  const AudioScreen(this.item, {super.key});
  @override
  State<AudioScreen> createState() => _AudState();
}
class _AudState extends State<AudioScreen> with SingleTickerProviderStateMixin {
  final ap = AudioPlayer(); Duration pos = Duration.zero, dur = Duration.zero; bool playing = false;
  late final AnimationController ac = AnimationController(vsync: this, duration: const Duration(seconds: 2))..repeat();
  final subs = <StreamSubscription>[];
  @override
  void initState() {
    super.initState();
    subs.add(ap.onPositionChanged.listen((p) { if (mounted) setState(() => pos = p); }));
    subs.add(ap.onDurationChanged.listen((d) { if (mounted) setState(() => dur = d); }));
    subs.add(ap.onPlayerStateChanged.listen((s) { if (mounted) setState(() => playing = s == PlayerState.playing); }));
    subs.add(ap.onPlayerComplete.listen((_) { if (mounted) setState(() { pos = Duration.zero; playing = false; }); }));
    ap.setSource(DeviceFileSource(widget.item.path!));
  }
  @override
  void dispose() { for (final s in subs) { s.cancel(); } ap.dispose(); ac.dispose(); super.dispose(); }
  Future<void> _toVideo() async {
    final v = await pickItem(context, 'video');
    if (v == null) return;
    v.meta['audioId'] = widget.item.id; await Store.I.upsert(v);
    if (mounted) toast(context, 'تم دمج الصوت مع الفيديو');
  }
  Future<void> _togglePlay() async {
    if (playing) {
      await ap.pause();
    } else {
      try { await ap.resume(); } catch (_) {}
      if (ap.state != PlayerState.playing) {
        await ap.play(DeviceFileSource(widget.item.path!));
      }
    }
  }
  @override
  Widget build(BuildContext context) => spaceScaffold(title: widget.item.title.isEmpty ? 'مشغل الصوت' : widget.item.title, body: Padding(padding: const EdgeInsets.all(16), child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
    SizedBox(height: 140, child: AnimatedBuilder(animation: ac, builder: (_, __) => CustomPaint(size: Size.infinite,
        painter: WavePainter(List.generate(32, (i) => .12 + .88 * (playing ? sin(ac.value * 6.28 * 2 + i * .6).abs() : .08)), ac.value * 4)))),
    Slider(value: dur.inMilliseconds == 0 ? 0 : (pos.inMilliseconds / dur.inMilliseconds).clamp(0.0, 1.0).toDouble(), activeColor: C.gold, onChanged: (v) => ap.seek(Duration(milliseconds: (v * dur.inMilliseconds).round()))),
    Text('${_fmt(pos)} / ${_fmt(dur)}', style: const TextStyle(color: C.cyan)),
    const SizedBox(height: 18),
    Wrap(spacing: 10, runSpacing: 10, alignment: WrapAlignment.center, children: [
      nbtn(playing ? 'إيقاف مؤقت' : 'تشغيل', C.green, _togglePlay, i: playing ? Icons.pause_rounded : Icons.play_arrow_rounded),
      nbtn('فتح خارجيًا', C.cyan, () => openExternal(context, widget.item.path), i: Icons.open_in_new_rounded),
      nbtn('إضافة لمشروع', C.gold, () => addToProject(context, widget.item), i: Icons.create_new_folder_rounded),
      nbtn('إضافة لفيديو', C.orange, _toVideo, i: Icons.movie_rounded)])])));
}

// ───────────── استوديو الفيديو ─────────────
List<String> splitParts(String t, int n) {
  final w = t.trim().split(RegExp(r'\s+')).where((e) => e.isNotEmpty).toList();
  if (w.isEmpty) return [];
  final k = max(1, (w.length / max(1, n)).ceil());
  return [for (var i = 0; i < w.length; i += k) w.sublist(i, min(w.length, i + k)).join(' ')];
}

class VideoScreen extends StatefulWidget {
  final Item item;
  const VideoScreen(this.item, {super.key});
  @override
  State<VideoScreen> createState() => _VidState();
}
class _VidState extends State<VideoScreen> {
  VideoPlayerController? vc; final ap = AudioPlayer(); bool ready = false;
  double ts = 0, te = 1, speed = 1, nStart = 0, nDur = 2; int nParts = 3; String nPos = 'bottom'; String? audioId;
  List<Map<String, dynamic>> texts = []; final tc = TextEditingController();

  @override
  void initState() {
    super.initState();
    final m = widget.item.meta;
    ts = (m['ts'] ?? 0).toDouble(); te = (m['te'] ?? 1).toDouble(); speed = (m['speed'] ?? 1).toDouble(); audioId = m['audioId'];
    texts = ((m['texts'] as List?) ?? []).map((e) => Map<String, dynamic>.from(e)).toList();
    vc = VideoPlayerController.file(File(widget.item.path!))..initialize().then((_) {
      if (!mounted) return;
      vc!.setPlaybackSpeed(speed); vc!.addListener(_tick); setState(() => ready = true);
    });
  }
  @override
  void dispose() { vc?.dispose(); ap.dispose(); tc.dispose(); super.dispose(); }
  void _tick() {
    final v = vc!.value, d = v.duration.inMilliseconds;
    if (d > 0 && v.isPlaying && v.position.inMilliseconds >= d * te) { vc!.pause(); ap.pause(); vc!.seekTo(Duration(milliseconds: (d * ts).round())); }
    if (mounted) setState(() {});
  }
  Future<void> _toggle() async {
    final v = vc!.value, d = v.duration.inMilliseconds;
    if (v.isPlaying) { await vc!.pause(); await ap.pause(); return; }
    if (v.position.inMilliseconds < d * ts || v.position.inMilliseconds >= d * te) await vc!.seekTo(Duration(milliseconds: (d * ts).round()));
    await vc!.play();
    final a = audioId == null ? null : Store.I.byId(audioId!);
    if (a?.path != null) { await ap.setPlaybackRate(speed); await ap.play(DeviceFileSource(a!.path!), position: vc!.value.position); }
  }
  Future<void> _save() async {
    widget.item.meta.addAll({'ts': ts, 'te': te, 'speed': speed, 'texts': texts, 'audioId': audioId});
    final ok = await Store.I.upsert(widget.item);
    if (mounted) toast(context, ok ? 'تم حفظ إعدادات الفيديو' : 'فشل الحفظ');
  }
  Alignment _al(String p) => p == 'top' ? Alignment.topCenter : p == 'mid' ? Alignment.center : Alignment.bottomCenter;

  @override
  Widget build(BuildContext context) {
    final v = vc?.value, dMs = v?.duration.inMilliseconds ?? 0, pMs = v?.position.inMilliseconds ?? 0, sec = pMs / 1000;
    final audios = Store.I.items.where((e) => e.type == 'audio').toList();
    return spaceScaffold(title: widget.item.title.isEmpty ? 'استوديو الفيديو' : widget.item.title,
      actions: [IconButton(icon: const Icon(Icons.create_new_folder_rounded, color: C.gold), onPressed: () => addToProject(context, widget.item))],
      body: ListView(padding: const EdgeInsets.all(12), children: [
        if (ready) AspectRatio(aspectRatio: v!.aspectRatio, child: Stack(children: [
          VideoPlayer(vc!),
          for (final t in texts) Builder(builder: (_) {
            final parts = splitParts(t['text'], t['n']), i = ((sec - t['start']) / t['dur']).floor();
            if (i < 0 || i >= parts.length) return const SizedBox();
            return Align(alignment: _al(t['pos']), child: Container(margin: const EdgeInsets.all(14), padding: const EdgeInsets.all(8), color: al(Colors.black, .5),
                child: Text(parts[i], textAlign: TextAlign.center, style: const TextStyle(color: C.gold, fontSize: 20, fontWeight: FontWeight.w800))));
          })])) else const SizedBox(height: 200, child: Center(child: CircularProgressIndicator(color: C.gold))),
        Slider(value: dMs == 0 ? 0 : (pMs / dMs).clamp(0.0, 1.0).toDouble(), activeColor: C.gold, onChanged: (x) => vc?.seekTo(Duration(milliseconds: (x * dMs).round()))),
        Row(mainAxisAlignment: MainAxisAlignment.center, children: [Text(_fmt(Duration(milliseconds: pMs)), style: const TextStyle(color: C.cyan)), const SizedBox(width: 14),
          nbtn(v?.isPlaying == true ? 'إيقاف' : 'تشغيل', C.green, _toggle, i: v?.isPlaying == true ? Icons.pause_rounded : Icons.play_arrow_rounded)]),
        const SizedBox(height: 10), Text('قص البداية والنهاية  ${(ts * 100).round()}% → ${(te * 100).round()}%', style: const TextStyle(color: C.gold)),
        RangeSlider(values: RangeValues(ts, te), onChanged: (r) => setState(() { ts = r.start; te = r.end; })),
        const Text('السرعة', style: TextStyle(color: C.gold)),
        Wrap(spacing: 6, children: [for (final s in [.25, .5, .75, 1.0, 1.25, 1.5, 2.0]) ChoiceChip(label: Text('${s}x', style: const TextStyle(color: C.white)), selected: speed == s, onSelected: (_) { setState(() => speed = s); vc?.setPlaybackSpeed(s); })]),
        const SizedBox(height: 10),
        NeonBox(color: C.purple, child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
          const Text('نص فوق الفيديو', style: TextStyle(color: C.gold, fontWeight: FontWeight.w800)),
          TextField(controller: tc, maxLines: 2, style: const TextStyle(color: C.white), decoration: const InputDecoration(hintText: 'اكتب النص...', hintStyle: TextStyle(color: Colors.white54))),
          Row(children: [const Text('الأجزاء', style: TextStyle(color: C.white)), Expanded(child: Slider(value: nParts.toDouble(), min: 1, max: 10, divisions: 9, label: '$nParts', onChanged: (x) => setState(() => nParts = x.round())))]),
          Row(children: [const Text('البداية', style: TextStyle(color: C.white)), Expanded(child: Slider(value: nStart, max: max(1, dMs / 1000), onChanged: (x) => setState(() => nStart = x)))]),
          Row(children: [const Text('المدة', style: TextStyle(color: C.white)), Expanded(child: Slider(value: nDur, min: .5, max: 8, onChanged: (x) => setState(() => nDur = x)))]),
          Wrap(spacing: 6, children: [for (final p in [['أعلى', 'top'], ['وسط', 'mid'], ['أسفل', 'bottom']]) ChoiceChip(label: Text(p[0], style: const TextStyle(color: C.white)), selected: nPos == p[1], onSelected: (_) => setState(() => nPos = p[1]))]),
          const SizedBox(height: 8),
          nbtn('إضافة النص', C.purple, () { if (tc.text.trim().isEmpty) return; setState(() => texts.add({'text': tc.text.trim(), 'n': nParts, 'start': nStart, 'dur': nDur, 'pos': nPos})); tc.clear(); }, i: Icons.add_rounded),
          for (var i = 0; i < texts.length; i++) ListTile(dense: true, title: Text(texts[i]['text'], maxLines: 1, overflow: TextOverflow.ellipsis, style: const TextStyle(color: C.white)), subtitle: Text('بداية ${texts[i]['start'].toStringAsFixed(1)}ث • ${texts[i]['n']} أجزاء', style: TextStyle(color: al(C.white, .6))),
              trailing: IconButton(icon: const Icon(Icons.close_rounded, color: C.red), onPressed: () => setState(() => texts.removeAt(i))))])),
        const SizedBox(height: 10),
        DropdownButtonFormField<String?>(value: audios.any((a) => a.id == audioId) ? audioId : null, dropdownColor: C.panel, style: const TextStyle(color: C.white), decoration: const InputDecoration(labelText: 'دمج صوت / تسجيل', labelStyle: TextStyle(color: C.cyan)),
            items: [const DropdownMenuItem(value: null, child: Text('بدون صوت', style: TextStyle(color: C.white))), for (final a in audios) DropdownMenuItem(value: a.id, child: Text(a.title.isEmpty ? 'صوت' : a.title, style: const TextStyle(color: C.white)))], onChanged: (x) => setState(() => audioId = x)),
        const SizedBox(height: 14), Center(child: nbtn('حفظ الإعدادات', C.gold, _save, i: Icons.save_rounded)), const SizedBox(height: 30)]));
  }
}

// ───────────── منطقة الأكواد ─────────────
const kLangs = [['Dart', 'dart'], ['Python', 'py'], ['JavaScript', 'js'], ['TypeScript', 'ts'], ['HTML', 'html'], ['CSS', 'css'], ['Java', 'java'], ['Kotlin', 'kt'], ['Swift', 'swift'], ['C', 'c'], ['C++', 'cpp'], ['C#', 'cs'],
  ['PHP', 'php'], ['Ruby', 'rb'], ['Go', 'go'], ['Rust', 'rs'], ['SQL', 'sql'], ['JSON', 'json'], ['XML', 'xml'], ['YAML', 'yaml'], ['Markdown', 'md'], ['Shell', 'sh'], ['Lua', 'lua'], ['TXT', 'txt']];

String detectLang(String s) {
  final t = s.trim();
  if (t.startsWith('{') || t.startsWith('[')) { try { jsonDecode(t); return 'JSON'; } catch (_) {} }
  final r = <String, RegExp>{
    'Dart': RegExp(r"import 'package:|void main\(|Widget build\(|\bfinal\s+\w+\s+\w+\s*="), 'PHP': RegExp(r'<\?php'), 'HTML': RegExp(r'<!DOCTYPE|<html|<div|<body', caseSensitive: false),
    'Python': RegExp(r'^\s*(def |import \w+|from \w+ import|print\()', multiLine: true), 'Java': RegExp(r'public\s+(static\s+)?(class|void)|System\.out'),
    'C++': RegExp(r'#include\s*<(iostream|vector)|std::'), 'C': RegExp(r'#include\s*<std(io|lib)\.h>'), 'SQL': RegExp(r'\b(SELECT|INSERT INTO|CREATE TABLE)\b', caseSensitive: false),
    'Go': RegExp(r'package main|func main\(\)'), 'Rust': RegExp(r'fn main\(\)|let mut '), 'Swift': RegExp(r'import SwiftUI|\bfunc\s+\w+\(.*\)\s*->|\blet\s+\w+\s*[:=]'),
    'Kotlin': RegExp(r'\bfun\s+\w+\(|\bval\s+\w+\s*[:=]'), 'TypeScript': RegExp(r':\s*(string|number|boolean)\b|interface\s+\w+'),
    'JavaScript': RegExp(r'\bconsole\.log|=>|\bconst\s+\w+\s*=|function\s+\w+\('), 'CSS': RegExp(r'[.#]?[\w-]+\s*\{[^}]*:[^}]*;'),
    'Shell': RegExp(r'^#!/bin/(ba)?sh|\becho\s', multiLine: true), 'XML': RegExp(r'<\?xml|^<\w+[^>]*>', multiLine: true), 'YAML': RegExp(r'^\w[\w-]*:\s', multiLine: true)};
  for (final e in r.entries) { if (e.value.hasMatch(s)) return e.key; }
  return 'TXT';
}

List<TextSpan> highlight(String code) {
  final kw = RegExp(r'^(abstract|as|async|await|break|case|catch|class|const|continue|def|default|do|else|enum|export|extends|false|final|finally|for|from|fn|fun|func|function|if|implements|import|in|interface|is|let|late|new|null|nil|None|override|package|private|public|return|static|struct|super|switch|this|throw|true|try|var|val|void|while|with|yield|int|bool|double|String|List|Map)$');
  final re = RegExp(r'(\/\/.*|#.*|--.*|\/\*[\s\S]*?\*\/|<!--[\s\S]*?-->)|("(?:\\.|[^"\\\n])*"|\x27(?:\\.|[^\x27\\\n])*\x27)|(\b\d+(?:\.\d+)?\b)|(\b[A-Za-z_]\w*\b)');
  final out = <TextSpan>[]; var last = 0;
  for (final m in re.allMatches(code)) {
    if (m.start > last) out.add(TextSpan(text: code.substring(last, m.start)));
    Color? c;
    if (m.group(1) != null) { c = const Color(0xFF7C8AA5); } else if (m.group(2) != null) { c = C.green; } else if (m.group(3) != null) { c = C.orange; } else if (kw.hasMatch(m.group(4)!)) { c = C.purple; }
    out.add(TextSpan(text: m.group(0), style: c == null ? null : TextStyle(color: c)));
    last = m.end;
  }
  if (last < code.length) out.add(TextSpan(text: code.substring(last)));
  return out;
}

class CodeScreen extends StatefulWidget {
  final Item item;
  const CodeScreen(this.item, {super.key});
  @override
  State<CodeScreen> createState() => _CodeState();
}
class _CodeState extends State<CodeScreen> {
  late final tt = TextEditingController(text: widget.item.title), cc = TextEditingController(text: widget.item.content);
  late String lang = widget.item.meta['lang'] ?? 'Dart'; bool preview = false;
  String get ext => kLangs.firstWhere((l) => l[0] == lang, orElse: () => ['TXT', 'txt'])[1];
  @override
  void dispose() { _saveNote(quiet: true); super.dispose(); }

  Future<void> _saveNote({bool quiet = false}) async {
    final it = widget.item;
    it.title = tt.text.trim();
    it.content = cc.text;
    it.meta['lang'] = lang;
    final ok = await Store.I.upsert(it);
    if (!quiet && mounted) toast(context, ok ? 'تم الحفظ' : 'فشل الحفظ');
  }

  Future<void> _saveAsFile() async {
    if (cc.text.trim().isEmpty) { toast(context, 'الكود فارغ'); return; }
    final p = await Store.I.newPath(ext);
    await File(p).writeAsString(cc.text, flush: true);
    final it = Item(id: uid(), type: 'code', title: tt.text.trim().isEmpty ? 'كود' : tt.text.trim(), content: cc.text, path: p, meta: {'lang': lang});
    await Store.I.upsert(it);
    if (mounted) toast(context, 'تم حفظ الملف بامتداد .$ext');
  }

  void _pickLang() {
    final q = ValueNotifier<String>('');
    showModalBottomSheet(context: context, backgroundColor: Colors.transparent, isScrollControlled: true, builder: (ctx) => Padding(padding: EdgeInsets.only(bottom: MediaQuery.of(ctx).viewInsets.bottom), child: Container(height: 500, decoration: BoxDecoration(color: C.panel, borderRadius: const BorderRadius.vertical(top: Radius.circular(20))), child: Column(children: [
      Padding(padding: const EdgeInsets.all(12), child: Row(children: [
        Expanded(child: TextField(onChanged: (v) => q.value = v, style: const TextStyle(color: C.white), decoration: const InputDecoration(hintText: 'ابحث عن لغة...', hintStyle: TextStyle(color: Colors.white54), prefixIcon: Icon(Icons.search, color: C.cyan)))),
        MicBtn(onText: (t) { q.value = t; }, locale: 'ar_EG'),
      ])),
      const Divider(color: Colors.white24),
      Expanded(child: ValueListenableBuilder<String>(valueListenable: q, builder: (_, qv, __) {
        final ql = qv.trim().toLowerCase();
        final filtered = kLangs.where((l) => ql.isEmpty || l[0].toLowerCase().contains(ql) || l[1].toLowerCase().contains(ql)).toList();
        return ListView(children: [for (final l in filtered) ListTile(leading: const Icon(Icons.code, color: C.gold), title: Text('${l[0]} (.${l[1]})', style: const TextStyle(color: C.white)), selected: l[0] == lang, onTap: () { Navigator.pop(ctx); setState(() => lang = l[0]); })]);
      })),
    ]))));
  }

  @override
  Widget build(BuildContext context) {
    final trimmedTitle = tt.text.trim();
    return spaceScaffold(
      title: trimmedTitle.isEmpty ? 'كود جديد' : trimmedTitle,
      actions: [
        IconButton(icon: const Icon(Icons.auto_awesome, color: C.gold), onPressed: () { final l = detectLang(cc.text); setState(() => lang = l); toast(context, 'تم اكتشاف: $l'); }, tooltip: 'اكتشاف تلقائي'),
        IconButton(icon: const Icon(Icons.volume_up, color: C.cyan), onPressed: () => ttsSheet(context, cc.text), tooltip: 'قراءة صوتية'),
        IconButton(icon: const Icon(Icons.copy, color: C.purple), onPressed: () { Clipboard.setData(ClipboardData(text: cc.text)); toast(context, 'تم النسخ'); }, tooltip: 'نسخ'),
        IconButton(icon: const Icon(Icons.save, color: C.green), onPressed: () => _saveNote(), tooltip: 'حفظ'),
      ],
      body: Column(children: [
        Padding(padding: const EdgeInsets.all(12), child: Row(children: [
          Expanded(child: TextField(controller: tt, onChanged: (_) => setState(() {}), style: const TextStyle(color: C.gold, fontWeight: FontWeight.bold, fontSize: 16), decoration: const InputDecoration(hintText: 'اسم الملف / العنوان...', hintStyle: TextStyle(color: Colors.white54)))),
          const SizedBox(width: 8),
          NeonButton(color: C.cyan, onTap: _pickLang, child: Row(mainAxisSize: MainAxisSize.min, children: [const Icon(Icons.language), const SizedBox(width: 4), Text('$lang .$ext')])),
        ])),
        Expanded(child: Padding(padding: const EdgeInsets.all(12), child: Container(decoration: BoxDecoration(color: const Color(0xFF060910), borderRadius: BorderRadius.circular(14), border: Border.all(color: al(C.gold, .4))), padding: const EdgeInsets.all(8), child: preview ?
          SingleChildScrollView(child: SelectableText.rich(TextSpan(style: const TextStyle(fontFamily: 'monospace', fontSize: 14, height: 1.5, color: C.white), children: highlight(cc.text)))) :
          TextField(controller: cc, maxLines: null, expands: true, keyboardType: TextInputType.multiline, style: const TextStyle(fontFamily: 'monospace', fontSize: 14, height: 1.5, color: C.white), decoration: const InputDecoration(hintText: 'الصق أو اكتب الكود هنا...', hintStyle: TextStyle(color: Colors.white38), border: InputBorder.none, filled: false), onChanged: (_) => setState(() {}))
        ))),
        Padding(padding: const EdgeInsets.all(12), child: Row(children: [
          Expanded(child: NeonButton(color: C.cyan, onTap: () => setState(() => preview = !preview), child: Row(mainAxisAlignment: MainAxisAlignment.center, children: [Icon(preview ? Icons.edit : Icons.visibility), const SizedBox(width: 6), Text(preview ? 'تعديل' : 'معاينة ملوّنة')]))),
          const SizedBox(width: 8),
          Expanded(child: NeonButton(color: C.green, onTap: _saveAsFile, child: Row(mainAxisAlignment: MainAxisAlignment.center, children: [const Icon(Icons.file_download), const SizedBox(width: 6), Text('حفظ كملف .$ext')]))),
        ])),
      ]),
    );
  }
}
<<<END>>>
<<<FILE:main.dart>>>
import 'dart:async';
import 'dart:io';
import 'dart:math';
import 'package:file_picker/file_picker.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'core.dart';
import 'media.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  SystemChrome.setSystemUIOverlayStyle(const SystemUiOverlayStyle(
    statusBarColor: Colors.transparent,
    statusBarIconBrightness: Brightness.light,
  ));
  await Store.I.init();
  runApp(const JessiApp());
}

class JessiApp extends StatelessWidget {
  const JessiApp({super.key});
  @override
  Widget build(BuildContext context) => MaterialApp(
        debugShowCheckedModeBanner: false,
        title: 'جيسي',
        theme: ThemeData.dark(useMaterial3: true).copyWith(
          scaffoldBackgroundColor: C.bg,
          colorScheme: const ColorScheme.dark(primary: C.gold, secondary: C.cyan),
          inputDecorationTheme: InputDecorationTheme(
            filled: true,
            fillColor: al(C.panel, .85),
            border: OutlineInputBorder(
              borderRadius: BorderRadius.circular(14),
              borderSide: BorderSide(color: al(C.cyan, .4)),
            ),
          ),
        ),
        builder: (c, w) => Directionality(textDirection: TextDirection.rtl, child: w!),
        home: const SplashScreen(),
      );
}

class SplashScreen extends StatefulWidget {
  const SplashScreen({super.key});
  @override
  State<SplashScreen> createState() => _SplashState();
}
class _SplashState extends State<SplashScreen> with SingleTickerProviderStateMixin {
  late final AnimationController _c = AnimationController(vsync: this, duration: const Duration(milliseconds: 2600))..forward();
  @override
  void initState() {
    super.initState();
    Future.delayed(const Duration(milliseconds: 2600), () {
      if (mounted) Navigator.of(context).pushReplacement(fx(const HomeScreen()));
    });
  }
  @override
  void dispose() { _c.dispose(); super.dispose(); }
  @override
  Widget build(BuildContext context) => SpaceBg(
        child: Scaffold(
          backgroundColor: Colors.transparent,
          body: Center(
            child: AnimatedBuilder(
              animation: _c,
              builder: (_, __) {
                final v = Curves.easeOutCubic.transform(_c.value);
                final pulse = 1.0 + 0.05 * sin(_c.value * pi * 4);
                return Column(mainAxisSize: MainAxisSize.min, children: [
                  Transform.scale(
                    scale: 0.85 + 0.15 * v * pulse,
                    child: Opacity(
                      opacity: v.clamp(0.0, 1.0),
                      child: ShaderMask(
                        shaderCallback: (r) => LinearGradient(colors: [C.gold, C.white, C.orange, C.gold]).createShader(r),
                        child: const Text(
                          'جيسي',
                          style: TextStyle(color: Colors.white, fontSize: 72, fontWeight: FontWeight.w900, letterSpacing: 4,
                              shadows: [Shadow(color: C.gold, blurRadius: 30), Shadow(color: C.cyan, blurRadius: 16)]),
                        ),
                      ),
                    ),
                  ),
                  const SizedBox(height: 14),
                  Opacity(
                    opacity: ((_c.value - 0.4).clamp(0.0, 1.0)),
                    child: Text('JESSI NOTES',
                        style: TextStyle(color: al(C.cyan, 0.9), fontSize: 18, fontWeight: FontWeight.w900, letterSpacing: 6,
                            shadows: [Shadow(color: C.cyan, blurRadius: 14)])),
                  ),
                  const SizedBox(height: 10),
                  Opacity(
                    opacity: ((_c.value - 0.55).clamp(0.0, 1.0)),
                    child: Text('مطور ميدو',
                        style: TextStyle(color: al(C.gold, 0.85), fontSize: 14, fontWeight: FontWeight.w800, letterSpacing: 2)),
                  ),
                ]);
              },
            ),
          ),
        ),
      );
}

void openItem(BuildContext c, Item it) {
  Widget? w;
  switch (it.type) {
    case 'text': w = EditorScreen(it); break;
    case 'image': w = ImageScreen(it); break;
    case 'audio': w = AudioScreen(it); break;
    case 'video': w = VideoScreen(it); break;
    case 'code': w = CodeScreen(it); break;
    default: openExternal(c, it.path);
  }
  if (w != null) Navigator.push(c, fx(w));
}

// ───────────── الشاشة الرئيسية ─────────────
class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});
  @override
  State<HomeScreen> createState() => _HomeState();
}
class _HomeState extends State<HomeScreen> {
  final q = TextEditingController();
  bool favOnly = false;
  String? proj;

  Future<void> _pick(String type, FileType ft, {List<String>? exts, bool multi = false}) async {
    final r = await FilePicker.platform.pickFiles(type: ft, allowedExtensions: exts, allowMultiple: multi);
    if (r == null) return;
    Item? last;
    for (final f in r.files) {
      if (f.path == null) continue;
      final p = await Store.I.importFile(f.path!);
      final it = Item(id: uid(), type: type, title: f.name, path: p);
      if (type == 'image') it.thumb = await makeThumb(p);
      await Store.I.upsert(it);
      last = it;
    }
    if (last != null && mounted && ['image', 'audio', 'video'].contains(type)) openItem(context, last);
  }

  void _add() {
    final o = <List<dynamic>>[
      ['أضف نص', Icons.notes_rounded, C.cyan, () => Navigator.push(context, fx(EditorScreen(Item(id: uid(), type: 'text'))))],
      ['أضف صورة', Icons.image_rounded, C.green, () => _pick('image', FileType.image)],
      ['أضف صوت', Icons.graphic_eq_rounded, C.purple, () => _pick('audio', FileType.audio)],
      ['أضف فيديو', Icons.movie_rounded, C.orange, () => _pick('video', FileType.video)],
      ['أضف مستند', Icons.description_rounded, C.gold, () => _pick('doc', FileType.custom, exts: ['pdf', 'doc', 'docx', 'txt', 'xls', 'xlsx', 'ppt', 'pptx'])],
      ['أضف ملفات', Icons.attach_file_rounded, C.white, () => _pick('file', FileType.any, multi: true)],
      ['أضف كود', Icons.code_rounded, C.red, () => Navigator.push(context, fx(CodeScreen(Item(id: uid(), type: 'code'))))],
      ['تسجيل صوتي', Icons.mic_rounded, C.orange, () => Navigator.push(context, fx(const RecordScreen()))],
    ];
    showModalBottomSheet(
      context: context,
      backgroundColor: Colors.transparent,
      isScrollControlled: true,
      builder: (ctx) => Padding(
        padding: const EdgeInsets.all(12),
        child: NeonBox(
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            const Text('ماذا تريد أن تفعل؟', style: TextStyle(color: C.gold, fontSize: 20, fontWeight: FontWeight.w900)),
            const SizedBox(height: 14),
            Wrap(spacing: 10, runSpacing: 10, alignment: WrapAlignment.center, children: [
              for (final e in o)
                SizedBox(
                  width: 150,
                  child: NeonButton(
                    color: e[2] as Color,
                    onTap: () {
                      Navigator.pop(ctx);
                      (e[3] as VoidCallback)();
                    },
                    child: Row(mainAxisAlignment: MainAxisAlignment.center, children: [
                      Icon(e[1] as IconData),
                      const SizedBox(width: 6),
                      Text(e[0] as String),
                    ]),
                  ),
                ),
            ]),
          ]),
        ),
      ),
    );
  }

  Future<void> _del(Item it) async {
    final ok = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        backgroundColor: C.panel,
        title: const Text('حذف العنصر؟', style: TextStyle(color: C.white)),
        content: const Text('سيتم حذف العنصر والملف المرفق نهائيًا.', style: TextStyle(color: Colors.white70)),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('إلغاء', style: TextStyle(color: C.cyan))),
          TextButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('حذف', style: TextStyle(color: C.red))),
        ],
      ),
    );
    if (ok == true) await Store.I.remove(it);
  }

  @override
  Widget build(BuildContext context) => SpaceBg(
        child: Scaffold(
          backgroundColor: Colors.transparent,
          floatingActionButton: PulseFab(onTap: _add),
          body: SafeArea(
            child: AnimatedBuilder(
              animation: Store.I,
              builder: (_, __) {
                final s = q.text.trim().toLowerCase();
                final list = Store.I.items
                    .where((i) =>
                        (!favOnly || i.fav) &&
                        (proj == null || i.projects.contains(proj)) &&
                        (s.isEmpty || i.title.toLowerCase().contains(s) || i.content.toLowerCase().contains(s)))
                    .toList();
                return Column(children: [
                  const AnimatedBrand(),
                  Padding(
                    padding: const EdgeInsets.fromLTRB(16, 6, 12, 6),
                    child: Row(children: [
                      Expanded(
                        child: TextField(
                          controller: q,
                          onChanged: (_) => setState(() {}),
                          style: const TextStyle(color: C.white),
                          decoration: InputDecoration(
                            hintText: 'ابحث في العناوين والمحتوى...',
                            hintStyle: TextStyle(color: al(C.white, .4)),
                            prefixIcon: const Icon(Icons.search, color: C.cyan),
                            suffixIcon: MicBtn(onText: (v) => setState(() => q.text = v)),
                            contentPadding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
                          ),
                        ),
                      ),
                      const SizedBox(width: 6),
                      IconButton(
                        onPressed: () => setState(() => favOnly = !favOnly),
                        icon: Icon(favOnly ? Icons.favorite_rounded : Icons.favorite_border_rounded, color: C.red),
                        tooltip: 'المفضلة',
                      ),
                      IconButton(
                        onPressed: () => Navigator.push(context, fx(const ProjectsScreen())),
                        icon: const Icon(Icons.folder_special_rounded, color: C.gold),
                        tooltip: 'المشاريع',
                      ),
                    ]),
                  ),
                  if (Store.I.projects.isNotEmpty)
                    SizedBox(
                      height: 38,
                      child: ListView(
                        scrollDirection: Axis.horizontal,
                        padding: const EdgeInsets.symmetric(horizontal: 12),
                        children: [
                          Padding(
                            padding: const EdgeInsets.only(left: 6),
                            child: ChoiceChip(
                              label: Text('الكل (${Store.I.items.length})', style: const TextStyle(fontSize: 12, color: C.white)),
                              selected: proj == null,
                              selectedColor: al(C.cyan, .35),
                              backgroundColor: al(C.panel, .8),
                              onSelected: (_) => setState(() => proj = null),
                            ),
                          ),
                          for (final p in Store.I.projects)
                            Padding(
                              padding: const EdgeInsets.only(left: 6),
                              child: ChoiceChip(
                                label: Text(p.name, style: const TextStyle(fontSize: 12, color: C.white)),
                                selected: proj == p.id,
                                selectedColor: al(Color(p.color), .4),
                                backgroundColor: al(C.panel, .8),
                                onSelected: (_) => setState(() => proj = proj == p.id ? null : p.id),
                              ),
                            ),
                        ],
                      ),
                    ),
                  Expanded(
                    child: list.isEmpty
                        ? Center(
                            child: Column(mainAxisSize: MainAxisSize.min, children: [
                              Icon(Icons.auto_awesome_rounded, color: al(C.gold, .6), size: 48),
                              const SizedBox(height: 8),
                              Text('ابدأ بإضافة أول عنصر من زر +', style: TextStyle(color: al(C.white, .55))),
                            ]),
                          )
                        : ListView.builder(
                            padding: const EdgeInsets.fromLTRB(14, 6, 14, 110),
                            itemCount: list.length,
                            itemBuilder: (c, i) {
                              final it = list[i];
                              final col = typeColor(it.type);
                              return Container(
                                margin: const EdgeInsets.only(bottom: 10),
                                decoration: BoxDecoration(
                                  color: al(C.panel, .9),
                                  borderRadius: BorderRadius.circular(14),
                                  border: Border.all(color: al(col, .45)),
                                ),
                                child: ListTile(
                                  onTap: () => openItem(context, it),
                                  leading: Container(
                                    width: 46,
                                    height: 46,
                                    decoration: BoxDecoration(
                                      color: al(col, .15),
                                      borderRadius: BorderRadius.circular(10),
                                      border: Border.all(color: al(col, .5)),
                                    ),
                                    child: it.thumb != null && File(it.thumb!).existsSync()
                                        ? ClipRRect(
                                            borderRadius: BorderRadius.circular(8),
                                            child: Image.file(File(it.thumb!), fit: BoxFit.cover),
                                          )
                                        : Icon(it.fav ? Icons.favorite_rounded : typeIcon(it.type), color: it.fav ? C.red : col),
                                  ),
                                  title: Text(
                                    it.title.isEmpty ? typeName(it.type) : it.title,
                                    maxLines: 1,
                                    overflow: TextOverflow.ellipsis,
                                    style: const TextStyle(color: C.white, fontWeight: FontWeight.bold),
                                  ),
                                  subtitle: Text(
                                    it.type == 'text' ? (it.content.isEmpty ? 'فارغة' : it.content) : typeName(it.type),
                                    maxLines: 1,
                                    overflow: TextOverflow.ellipsis,
                                    style: TextStyle(color: al(C.white, .55), fontSize: 12),
                                  ),
                                  trailing: PopupMenuButton<String>(
                                    icon: const Icon(Icons.more_vert, color: Colors.white70),
                                    color: C.panel,
                                    onSelected: (v) {
                                      if (v == 'fav') {
                                        it.fav = !it.fav;
                                        Store.I.upsert(it);
                                      } else if (v == 'proj') {
                                        addToProject(context, it);
                                      } else if (v == 'del') {
                                        _del(it);
                                      }
                                    },
                                    itemBuilder: (_) => [
                                      PopupMenuItem(value: 'fav', child: Text(it.fav ? 'إزالة من المفضلة' : 'إضافة للمفضلة', style: const TextStyle(color: C.white))),
                                      const PopupMenuItem(value: 'proj', child: Text('إضافة إلى مشروع', style: TextStyle(color: C.white))),
                                      const PopupMenuItem(value: 'del', child: Text('حذف', style: TextStyle(color: C.red))),
                                    ],
                                  ),
                                ),
                              );
                            },
                          ),
                  ),
                ]);
              },
            ),
          ),
        ),
      );
}

// ───────────── محرر النصوص ─────────────
class EditorScreen extends StatefulWidget {
  final Item item;
  const EditorScreen(this.item, {super.key});
  @override
  State<EditorScreen> createState() => _EditorState();
}
class _EditorState extends State<EditorScreen> {
  late final TextEditingController titleCtrl = TextEditingController(text: widget.item.title);
  late final TextEditingController bodyCtrl = TextEditingController(text: widget.item.content);
  TextEditingController? _active;
  bool _kb = true;
  bool _closing = false;
  String _status = 'جاهز';
  Color _statusColor = C.cyan;
  Timer? _deb;
  Timer? _flashT;
  Color _flashCol = C.gold;
  bool _flashing = false;

  @override
  void initState() {
    super.initState();
    _active = bodyCtrl;
    titleCtrl.addListener(_changed);
    bodyCtrl.addListener(_changed);
  }

  @override
  void dispose() {
    _deb?.cancel();
    _flashT?.cancel();
    titleCtrl.dispose();
    bodyCtrl.dispose();
    super.dispose();
  }

  void _changed() {
    if (mounted) {
      setState(() {
        _status = 'جارٍ الحفظ...';
        _statusColor = C.gold;
      });
    }
    _deb?.cancel();
    _deb = Timer(const Duration(milliseconds: 500), _save);
  }

  Future<void> _save() async {
    widget.item.title = titleCtrl.text;
    widget.item.content = bodyCtrl.text;
    final ok = await Store.I.upsert(widget.item);
    if (mounted) {
      setState(() {
        _status = ok ? 'تم الحفظ' : 'فشل الحفظ';
        _statusColor = ok ? C.green : C.red;
      });
    }
  }

  Future<void> _finish() async {
    if (_closing) return;
    _closing = true;
    _deb?.cancel();
    await _save();
    if (!mounted) return;
    Navigator.pop(context);
  }

  void _flash(Color c) {
    _flashT?.cancel();
    setState(() {
      _flashCol = c;
      _flashing = true;
    });
    _flashT = Timer(const Duration(milliseconds: 650), () {
      if (mounted) setState(() => _flashing = false);
    });
  }

  void _beautify() {
    final c = _active ?? bodyCtrl;
    var s = c.text.trim().replaceAll(RegExp(r'[ \t]+'), ' ');
    s = s.replaceAll(RegExp(r'\s+([،,.!?;:])'), r'$1');
    s = s.replaceAll(RegExp(r'([،,.!?;:])(?=[^\s\n])'), r'$1 ');
    final lines = s.split('\n').map((l) => l.trim()).where((l) => l.isNotEmpty).toList();
    c.text = lines.join('\n');
    c.selection = TextSelection.collapsed(offset: c.text.length);
    _flash(C.gold);
    _changed();
  }

  @override
  Widget build(BuildContext context) {
    return PopScope(
      canPop: false,
      onPopInvokedWithResult: (didPop, _) {
        if (!didPop) _finish();
      },
      child: SpaceBg(
        child: Scaffold(
          backgroundColor: Colors.transparent,
          body: SafeArea(
            child: Column(children: [
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 4),
                child: Row(children: [
                  IconButton(onPressed: _finish, icon: const Icon(Icons.arrow_back, color: C.white)),
                  const Expanded(
                    child: Text('محرر الملاحظات', textAlign: TextAlign.center, style: TextStyle(color: C.white, fontWeight: FontWeight.bold, fontSize: 17)),
                  ),
                  IconButton(
                    onPressed: () {
                      widget.item.fav = !widget.item.fav;
                      Store.I.upsert(widget.item);
                      setState(() {});
                    },
                    icon: Icon(widget.item.fav ? Icons.favorite : Icons.favorite_border, color: widget.item.fav ? C.red : C.white),
                  ),
                  IconButton(onPressed: () => ttsSheet(context, bodyCtrl.text), icon: const Icon(Icons.volume_up, color: C.cyan)),
                  IconButton(
                    onPressed: () {
                      _deb?.cancel();
                      _save();
                      _flash(C.cyan);
                    },
                    icon: const Icon(Icons.check_circle_outline, color: C.green),
                  ),
                ]),
              ),
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 14),
                child: TextField(
                  controller: titleCtrl,
                  readOnly: true,
                  showCursor: true,
                  onTap: () => setState(() {
                    _active = titleCtrl;
                    _kb = true;
                  }),
                  style: const TextStyle(color: C.gold, fontSize: 20, fontWeight: FontWeight.bold),
                  decoration: InputDecoration(
                    hintText: 'أضف عنوان...',
                    hintStyle: TextStyle(color: al(C.white, .4), fontSize: 18),
                  ),
                ),
              ),
              const SizedBox(height: 4),
              SizedBox(
                height: 38,
                child: ListView(
                  scrollDirection: Axis.horizontal,
                  padding: const EdgeInsets.symmetric(horizontal: 12),
                  children: [
                    _tool('مظبط الكلام', Icons.auto_fix_high, C.gold, _beautify),
                    _tool('عنوان', Icons.title, C.cyan, () {
                      _active?.text = '${_active?.text ?? ''}\n# ';
                      _flash(C.cyan);
                    }),
                    _tool('نقاط', Icons.format_list_bulleted, C.green, () {
                      _active?.text = '${_active?.text ?? ''}\n• ';
                      _flash(C.green);
                    }),
                    _tool('اقتباس', Icons.format_quote, C.purple, () {
                      _active?.text = '${_active?.text ?? ''}\n> ';
                      _flash(C.purple);
                    }),
                    _tool('فاصل', Icons.horizontal_rule, C.orange, () {
                      _active?.text = '${_active?.text ?? ''}\n---\n';
                      _flash(C.orange);
                    }),
                    _tool('تاريخ', Icons.calendar_today, C.cyan, () {
                      final n = DateTime.now();
                      _active?.text = '${_active?.text ?? ''}\n[${n.year}/${n.month.toString().padLeft(2, '0')}/${n.day.toString().padLeft(2, '0')}] ';
                      _flash(C.cyan);
                    }),
                    _tool('حفظ ككود', Icons.code, C.green, () async {
                      final code = bodyCtrl.text;
                      if (code.trim().isEmpty) return;
                      final lang = detectLang(code);
                      final ext = kLangs.firstWhere((l) => l[0] == lang, orElse: () => ['TXT', 'txt'])[1];
                      final p = await Store.I.newPath(ext);
                      await File(p).writeAsString(code, flush: true);
                      final it = Item(
                        id: uid(),
                        type: 'code',
                        title: titleCtrl.text.isEmpty ? 'كود' : titleCtrl.text,
                        content: code,
                        path: p,
                        meta: {'lang': lang},
                      );
                      await Store.I.upsert(it);
                      if (mounted) {
                        _flash(C.green);
                        toast(context, 'تم حفظ الكود كملف .$ext');
                      }
                    }),
                  ],
                ),
              ),
              const SizedBox(height: 4),
              Expanded(
                child: Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 14),
                  child: AnimatedContainer(
                    duration: const Duration(milliseconds: 220),
                    decoration: BoxDecoration(
                      color: al(C.panel, .78),
                      borderRadius: BorderRadius.circular(16),
                      border: Border.all(
                        color: _flashing ? _flashCol : al(C.cyan, .45),
                        width: _flashing ? 2.2 : 1.2,
                      ),
                      boxShadow: _flashing ? [BoxShadow(color: al(_flashCol, .5), blurRadius: 18)] : null,
                    ),
                    child: TextField(
                      controller: bodyCtrl,
                      readOnly: true,
                      maxLines: null,
                      expands: true,
                      textAlignVertical: TextAlignVertical.top,
                      onTap: () => setState(() {
                        _active = bodyCtrl;
                        _kb = true;
                      }),
                      cursorColor: C.cyan,
                      style: const TextStyle(color: C.white, fontSize: 16, height: 1.6),
                      decoration: InputDecoration(
                        hintText: 'اكتب أفكارك هنا...',
                        hintStyle: TextStyle(color: al(C.white, .4)),
                        border: InputBorder.none,
                        contentPadding: const EdgeInsets.all(14),
                      ),
                    ),
                  ),
                ),
              ),
              Padding(
                padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 4),
                child: Row(children: [
                  Icon(Icons.cloud_done_outlined, color: _statusColor, size: 18),
                  const SizedBox(width: 6),
                  Text(_status, style: TextStyle(color: _statusColor, fontSize: 12, fontWeight: FontWeight.w600)),
                  const Spacer(),
                  IconButton(
                    onPressed: () => setState(() => _kb = !_kb),
                    icon: Icon(_kb ? Icons.keyboard_hide : Icons.keyboard, color: C.cyan),
                  ),
                  NeonButton(
                    color: C.green,
                    pad: const EdgeInsets.symmetric(horizontal: 14, vertical: 8),
                    onTap: _finish,
                    child: const Text('حفظ'),
                  ),
                ]),
              ),
              if (_kb)
                NeonKeyboard(
                  controller: _active ?? bodyCtrl,
                  onChanged: _changed,
                  onEnter: () {
                    insertText(_active ?? bodyCtrl, '\n');
                    _changed();
                  },
                ),
            ]),
          ),
        ),
      ),
    );
  }

  Widget _tool(String label, IconData icon, Color col, VoidCallback onTap) {
    return Padding(
      padding: const EdgeInsets.only(left: 8),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(10),
        child: Container(
          padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 6),
          decoration: BoxDecoration(
            color: al(C.panel, .88),
            borderRadius: BorderRadius.circular(10),
            border: Border.all(color: al(col, .6)),
          ),
          child: Row(mainAxisSize: MainAxisSize.min, children: [
            Icon(icon, size: 15, color: col),
            const SizedBox(width: 5),
            Text(label, style: const TextStyle(color: C.white, fontSize: 12, fontWeight: FontWeight.w600)),
          ]),
        ),
      ),
    );
  }
}

// ───────────── شاشة المشاريع ─────────────
class ProjectsScreen extends StatelessWidget {
  const ProjectsScreen({super.key});

  Future<void> _edit(BuildContext context, [Project? existing]) async {
    final nameCtrl = TextEditingController(text: existing?.name ?? '');
    int color = existing?.color ?? C.gold.value;
    final ok = await showDialog<bool>(
      context: context,
      builder: (ctx) => StatefulBuilder(
        builder: (c, set) => AlertDialog(
          backgroundColor: C.panel,
          title: Text(existing == null ? 'مشروع جديد' : 'تعديل المشروع', style: const TextStyle(color: C.white)),
          content: Column(mainAxisSize: MainAxisSize.min, children: [
            TextField(
              controller: nameCtrl,
              style: const TextStyle(color: C.white),
              decoration: const InputDecoration(hintText: 'اسم المشروع...', hintStyle: TextStyle(color: Colors.white54)),
            ),
            const SizedBox(height: 14),
            Wrap(spacing: 8, children: [
              for (final col in C.neon)
                GestureDetector(
                  onTap: () => set(() => color = col.value),
                  child: Container(
                    width: 32,
                    height: 32,
                    decoration: BoxDecoration(
                      color: col,
                      shape: BoxShape.circle,
                      border: Border.all(color: color == col.value ? C.white : Colors.transparent, width: 2.5),
                    ),
                  ),
                ),
            ]),
          ]),
          actions: [
            TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('إلغاء', style: TextStyle(color: C.cyan))),
            TextButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('حفظ', style: TextStyle(color: C.green))),
          ],
        ),
      ),
    );
    if (ok != true) return;
    final name = nameCtrl.text.trim();
    if (name.isEmpty) return;
    if (existing == null) {
      await Store.I.addProject(name, color);
    } else {
      existing.name = name;
      existing.color = color;
      await Store.I.save();
      Store.I.notifyListeners();
    }
  }

  Future<void> _delete(BuildContext context, Project p) async {
    final ok = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        backgroundColor: C.panel,
        title: const Text('حذف المشروع؟', style: TextStyle(color: C.white)),
        content: Text('حذف "${p.name}"؟ لن يتم حذف العناصر نفسها.', style: const TextStyle(color: Colors.white70)),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('إلغاء', style: TextStyle(color: C.cyan))),
          TextButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('حذف', style: TextStyle(color: C.red))),
        ],
      ),
    );
    if (ok == true) await Store.I.removeProject(p);
  }

  void _open(BuildContext context, Project p) {
    final items = Store.I.items.where((e) => e.projects.contains(p.id)).toList();
    showModalBottomSheet(
      context: context,
      backgroundColor: Colors.transparent,
      isScrollControlled: true,
      builder: (ctx) => Padding(
        padding: const EdgeInsets.all(12),
        child: NeonBox(
          color: Color(p.color),
          child: Column(mainAxisSize: MainAxisSize.min, children: [
            Row(children: [
              Icon(Icons.folder_rounded, color: Color(p.color), size: 26),
              const SizedBox(width: 8),
              Expanded(child: Text(p.name, style: const TextStyle(color: C.white, fontSize: 18, fontWeight: FontWeight.bold))),
              Text('${items.length} عنصر', style: TextStyle(color: al(C.white, .55), fontSize: 12)),
            ]),
            const SizedBox(height: 8),
            if (items.isEmpty)
              Padding(
                padding: const EdgeInsets.all(16),
                child: Text('المشروع فارغ — أضف عناصر من القائمة الرئيسية', style: TextStyle(color: al(C.white, .55))),
              )
            else
              SizedBox(
                height: min(360, items.length * 64.0),
                child: ListView.builder(
                  itemCount: items.length,
                  itemBuilder: (c, i) {
                    final it = items[i];
                    final col = typeColor(it.type);
                    return ListTile(
                      leading: Icon(typeIcon(it.type), color: col),
                      title: Text(it.title.isEmpty ? typeName(it.type) : it.title, style: const TextStyle(color: C.white)),
                      subtitle: Text(typeName(it.type), style: TextStyle(color: al(C.white, .55), fontSize: 11)),
                      trailing: IconButton(
                        icon: const Icon(Icons.remove_circle, color: C.red),
                        onPressed: () async {
                          it.projects.remove(p.id);
                          await Store.I.upsert(it);
                          if (ctx.mounted) Navigator.pop(ctx);
                        },
                      ),
                    );
                  },
                ),
              ),
          ]),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) => spaceScaffold(
        title: 'المشاريع',
        actions: [
          IconButton(
            icon: const Icon(Icons.add, color: C.gold),
            onPressed: () => _edit(context),
            tooltip: 'مشروع جديد',
          ),
        ],
        body: AnimatedBuilder(
          animation: Store.I,
          builder: (_, __) {
            final ps = Store.I.projects;
            if (ps.isEmpty) {
              return Center(
                child: Column(mainAxisSize: MainAxisSize.min, children: [
                  const Icon(Icons.folder_special_rounded, color: C.gold, size: 64),
                  const SizedBox(height: 12),
                  Text('لا توجد مشاريع بعد', style: TextStyle(color: al(C.white, .7))),
                  const SizedBox(height: 12),
                  nbtn('إنشاء أول مشروع', C.gold, () => _edit(context), i: Icons.add_rounded),
                ]),
              );
            }
            return ListView.builder(
              padding: const EdgeInsets.all(14),
              itemCount: ps.length,
              itemBuilder: (c, i) {
                final pr = ps[i];
                final col = Color(pr.color);
                final cnt = Store.I.items.where((e) => e.projects.contains(pr.id)).length;
                return Container(
                  margin: const EdgeInsets.only(bottom: 10),
                  decoration: BoxDecoration(
                    color: al(C.panel, .9),
                    borderRadius: BorderRadius.circular(14),
                    border: Border.all(color: al(col, .55)),
                  ),
                  child: ListTile(
                    onTap: () => _open(context, pr),
                    leading: Container(
                      width: 44,
                      height: 44,
                      decoration: BoxDecoration(
                        color: al(col, .18),
                        borderRadius: BorderRadius.circular(10),
                        border: Border.all(color: al(col, .6)),
                      ),
                      child: Icon(Icons.folder_rounded, color: col),
                    ),
                    title: Text(pr.name, style: const TextStyle(color: C.white, fontWeight: FontWeight.bold)),
                    subtitle: Text('$cnt عنصر', style: TextStyle(color: al(C.white, .55), fontSize: 12)),
                    trailing: PopupMenuButton<String>(
                      color: C.panel,
                      icon: const Icon(Icons.more_vert, color: Colors.white70),
                      onSelected: (v) {
                        if (v == 'edit') _edit(context, pr);
                        if (v == 'del') _delete(context, pr);
                      },
                      itemBuilder: (_) => const [
                        PopupMenuItem(value: 'edit', child: Text('تعديل الاسم واللون', style: TextStyle(color: C.white))),
                        PopupMenuItem(value: 'del', child: Text('حذف', style: TextStyle(color: C.red))),
                      ],
                    ),
                  ),
                );
              },
            );
          },
        ),
      );
}
<<<END>>>
