<<<FILE:models.dart>>>
import 'package:path/path.dart' as p;

class Note {
  final String id, title, body, type;
  final String? path, ext, orig;
  final int? size;
  final bool fav;
  final String? projectId;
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
    this.projectId,
    required this.created,
    required this.mod,
  });

  Note cp({String? t, String? b, bool? f, String? pid}) => Note(
    id: id,
    title: t ?? title,
    body: b ?? body,
    type: type,
    path: path,
    ext: ext,
    orig: orig,
    size: size,
    fav: f ?? fav,
    projectId: pid ?? projectId,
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
    'projectId': projectId,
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
    projectId: j['projectId'] as String?,
    created: DateTime.tryParse('${j['created']}') ?? DateTime.now(),
    mod: DateTime.tryParse('${j['mod']}') ?? DateTime.now(),
  );

  String get kind {
    if (type == 'image') return 'image';
    if (type == 'audio') return 'audio';
    if (type == 'video') return 'video';
    if (type == 'code') return 'code';
    if (type == 'document') return 'document';
    if (type == 'file') return 'file';
    return 'text';
  }

  String get displayExt {
    if (type == 'code' && ext != null && ext!.isNotEmpty) return '.$ext';
    return ext == null ? '' : '.$ext';
  }

  String get fileBase {
    if (orig == null) return title;
    return p.basenameWithoutExtension(orig!);
  }
}

class Project {
  final String id, name, color;
  final DateTime created, mod;

  const Project({
    required this.id,
    required this.name,
    this.color = '#22E6FF',
    required this.created,
    required this.mod,
  });

  Project cp({String? n, String? c}) => Project(
    id: id,
    name: n ?? name,
    color: c ?? color,
    created: created,
    mod: DateTime.now(),
  );

  Map<String, dynamic> toJ() => {
    'id': id,
    'name': name,
    'color': color,
    'created': created.toIso8601String(),
    'mod': mod.toIso8601String(),
  };

  factory Project.fromJ(Map<String, dynamic> j) => Project(
    id: '${j['id']}',
    name: '${j['name'] ?? 'مشروع'}',
    color: '${j['color'] ?? '#22E6FF'}',
    created: DateTime.tryParse('${j['created']}') ?? DateTime.now(),
    mod: DateTime.tryParse('${j['mod']}') ?? DateTime.now(),
  );
}

class CodeLang {
  final String name, ext, color;
  const CodeLang(this.name, this.ext, this.color);
}

const kCodeLangs = <CodeLang>[
  CodeLang('Dart', 'dart', '#22E6FF'),
  CodeLang('Python', 'py', '#FFC857'),
  CodeLang('JavaScript', 'js', '#FFD43B'),
  CodeLang('TypeScript', 'ts', '#3178C6'),
  CodeLang('HTML', 'html', '#E34F26'),
  CodeLang('CSS', 'css', '#1572B6'),
  CodeLang('Java', 'java', '#B07219'),
  CodeLang('Kotlin', 'kt', '#A97BFF'),
  CodeLang('Swift', 'swift', '#F05138'),
  CodeLang('C', 'c', '#555555'),
  CodeLang('C++', 'cpp', '#F34B7D'),
  CodeLang('C#', 'cs', '#178600'),
  CodeLang('PHP', 'php', '#777BB4'),
  CodeLang('Ruby', 'rb', '#701516'),
  CodeLang('Go', 'go', '#00ADD8'),
  CodeLang('Rust', 'rs', '#DEA584'),
  CodeLang('SQL', 'sql', '#E38C00'),
  CodeLang('JSON', 'json', '#292929'),
  CodeLang('XML', 'xml', '#0060AC'),
  CodeLang('YAML', 'yaml', '#CB171E'),
  CodeLang('Markdown', 'md', '#083FA1'),
  CodeLang('Shell', 'sh', '#89E051'),
  CodeLang('Plain Text', 'txt', '#888888'),
];

String detectLangExt(String code) {
  final c = code.toLowerCase();
  if (c.contains('import \'package:') || c.contains('void main(') || c.contains('widget build(')) return 'dart';
  if (c.contains('def ') && c.contains(':')) return 'py';
  if (c.contains('function ') || c.contains('const ') || c.contains('=>')) return 'js';
  if (c.contains('<html') || c.contains('<!doctype')) return 'html';
  if (c.contains('<?php')) return 'php';
  if (c.contains('package ') && c.contains('func ')) return 'go';
  if (c.contains('fn ') && c.contains('let mut')) return 'rs';
  if (c.contains('public class ') || c.contains('system.out')) return 'java';
  if (c.contains('select ') && c.contains(' from ')) return 'sql';
  if (c.startsWith('{') || c.startsWith('[')) return 'json';
  return 'txt';
}
<<<END>>>

<<<FILE:storage.dart>>>
import 'dart:convert';
import 'dart:io';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';
import 'models.dart';

Future<Directory> rootDir() async {
  final s = await getApplicationSupportDirectory();
  final d = Directory(p.join(s.path, 'JESSI_NOTES'));
  if (!await d.exists()) await d.create(recursive: true);
  return d;
}

Future<File> notesFile() async => File(p.join((await rootDir()).path, 'notes.json'));
Future<File> projectsFile() async => File(p.join((await rootDir()).path, 'projects.json'));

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

Future<List<Project>> loadProjects() async {
  final f = await projectsFile();
  for (final c in [f, File('${f.path}.bak')]) {
    try {
      if (!await c.exists()) continue;
      final raw = await c.readAsString();
      if (raw.trim().isEmpty) continue;
      final list = jsonDecode(raw) as List;
      return list.map((e) => Project.fromJ(Map<String, dynamic>.from(e as Map))).toList();
    } catch (_) { continue; }
  }
  return [];
}

Future<void> saveProjects(List<Project> projects) async {
  final f = await projectsFile();
  final tmp = File('${f.path}.tmp');
  await tmp.writeAsString(jsonEncode(projects.map((x) => x.toJ()).toList()), flush: true);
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

Future<String> saveCodeAsFile(String code, String ext) async {
  final root = await rootDir();
  final dir = Directory(p.join(root.path, 'codes'));
  if (!await dir.exists()) await dir.create(recursive: true);
  final name = '${DateTime.now().microsecondsSinceEpoch}.$ext';
  final f = File(p.join(dir.path, name));
  await f.writeAsString(code, flush: true);
  return 'codes/$name';
}

Future<void> deleteAttachment(String? rel) async {
  if (rel == null || rel.isEmpty) return;
  try {
    final abs = await resolvePath(rel);
    final f = File(abs);
    if (await f.exists()) await f.delete();
  } catch (_) {}
}
<<<END>>>

<<<FILE:app_theme.dart>>>
import 'package:flutter/material.dart';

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

Color hexColor(String hex, {Color fallback = kCyan}) {
  try {
    final h = hex.replaceAll('#', '');
    if (h.length == 6) return Color(int.parse('FF$h', radix: 16));
    if (h.length == 8) return Color(int.parse(h, radix: 16));
  } catch (_) {}
  return fallback;
}

Color colorForType(String type) {
  switch (type) {
    case 'image': return kCyan;
    case 'audio': return kPurple;
    case 'video': return kOrange;
    case 'code': return kGreen;
    case 'document': return kGold;
    case 'file': return kOrange;
    default: return kGreen;
  }
}

IconData iconForType(String type) {
  switch (type) {
    case 'image': return Icons.image_outlined;
    case 'audio': return Icons.headphones;
    case 'video': return Icons.movie_outlined;
    case 'code': return Icons.code;
    case 'document': return Icons.description_outlined;
    case 'file': return Icons.folder_outlined;
    default: return Icons.notes;
  }
}
<<<END>>>

<<<FILE:main.dart>>>
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'app_theme.dart';
import 'screens/home_screen.dart';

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
<<<END>>>
<<<FILE:space_bg.dart>>>
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter/scheduler.dart';
import 'app_theme.dart';

class SpaceBg extends StatefulWidget {
  final Widget child;
  const SpaceBg({super.key, required this.child});
  @override
  State<SpaceBg> createState() => _SpaceBgState();
}

class _Star3D {
  double x, y, z;
  double vx = 0, vy = 0;
  double phase;
  Color color;
  _Star3D({
    required this.x,
    required this.y,
    required this.z,
    required this.phase,
    required this.color,
  });
}

class _Flash {
  double x, y, age = 0, maxAge = 0.55, maxR;
  Color color;
  _Flash(this.x, this.y, this.color, this.maxR);
}

class _SpaceBgState extends State<SpaceBg> with SingleTickerProviderStateMixin {
  late final Ticker _ticker;
  final List<_Star3D> _stars = [];
  final List<_Flash> _flashes = [];
  final ValueNotifier<int> _repaint = ValueNotifier(0);
  final Random _rnd = Random();
  Offset? _touch;
  Duration _last = Duration.zero;
  double _time = 0;
  Size _size = Size.zero;

  static const _palette = <Color>[
    Color(0xFFFFFFFF),
    Color(0xFFBFE8FF),
    Color(0xFFFFF1C1),
    Color(0xFFFFC87A),
    Color(0xFFD6B8FF),
    Color(0xFFFF9E9E),
    Color(0xFF9BF6FF),
  ];

  @override
  void initState() {
    super.initState();
    for (var i = 0; i < 230; i++) {
      _stars.add(_spawnStar(initial: true));
    }
    _ticker = createTicker(_onTick)..start();
  }

  _Star3D _spawnStar({bool initial = false}) {
    final w = _size.width > 0 ? _size.width : 400.0;
    final h = _size.height > 0 ? _size.height : 800.0;
    final short = min(w, h);
    final spanX = (w / short) * 2.2;
    final spanY = (h / short) * 2.2;
    return _Star3D(
      x: (_rnd.nextDouble() * 2 - 1) * spanX,
      y: (_rnd.nextDouble() * 2 - 1) * spanY,
      z: initial ? (0.12 + _rnd.nextDouble() * 2.8) : (2.7 + _rnd.nextDouble() * 0.5),
      phase: _rnd.nextDouble() * pi * 2,
      color: _palette[_rnd.nextInt(_palette.length)],
    );
  }

  void _onTick(Duration elapsed) {
    final dt = ((elapsed - _last).inMicroseconds / 1e6).clamp(0.0, 0.05).toDouble();
    _last = elapsed;
    if (dt <= 0 || _size.width <= 0) return;
    _time += dt;
    _updatePhysics(dt);
    _repaint.value++;
  }

  void _updatePhysics(double dt) {
    final w = _size.width;
    final h = _size.height;
    final short = min(w, h);
    final fov = short * 0.92;
    final cx = w / 2;
    final cy = h / 2;

    // الثقب الأسود
    final bhX = w * 0.5;
    final bhY = h * 0.38;
    final bhR = short * 0.085;
    final bhInfluence = bhR * 7.5;

    final touch = _touch;
    final touchR = short * 0.48;

    for (final s in _stars) {
      // سرعة السفر للأمام في الفضاء
      s.z -= (0.42 + s.z * 0.10) * dt;

      // تطبيق سرعة ارتداد/انجذاب سابقة
      s.x += s.vx * dt;
      s.y += s.vy * dt;
      final damp = (1.0 - 1.8 * dt).clamp(0.0, 1.0).toDouble();
      s.vx *= damp;
      s.vy *= damp;

      if (s.z <= 0.06) {
        final ns = _spawnStar();
        s.x = ns.x;
        s.y = ns.y;
        s.z = ns.z;
        s.phase = ns.phase;
        s.color = ns.color;
        s.vx = 0;
        s.vy = 0;
        continue;
      }

      // إسقاط ثلاثي الأبعاد على الشاشة
      final scale = 1.0 / s.z;
      final sx = cx + s.x * fov * scale;
      final sy = cy + s.y * fov * scale;

      // 1) جاذبية الثقب الأسود
      final dx = bhX - sx;
      final dy = bhY - sy;
      final dist = sqrt(dx * dx + dy * dy) + 0.001;
      if (dist < bhInfluence) {
        final p = (1.0 - dist / bhInfluence).clamp(0.0, 1.0).toDouble();
        final pull = p * p * 3.4;
        // سحب نحو المركز
        s.x += (dx / fov) * pull * dt * s.z * 1.8;
        s.y += (dy / fov) * pull * dt * s.z * 1.8;
        // دوران حلزوني (دوامة)
        final tx = -dy / dist;
        final ty = dx / dist;
        final swirl = p * 2.6 * dt;
        s.x += tx * swirl * 0.55;
        s.y += ty * swirl * 0.55;
        // بعض النجوم تفلت بسرعة حول الثقب
        if (p > 0.45 && s.z > 0.65 && _rnd.nextDouble() < 0.04) {
          s.vx += tx * 2.2;
          s.vy += ty * 2.2;
        }
        // بلع النجم عند أفق الحدث
        if (dist < bhR * 1.05) {
          final edgeX = bhX + (dx / dist) * bhR;
          final edgeY = bhY + (dy / dist) * bhR;
          if (_flashes.length < 45) {
            _flashes.add(_Flash(edgeX, edgeY, s.color, bhR * 1.6));
          }
          final ns = _spawnStar();
          s.x = ns.x;
          s.y = ns.y;
          s.z = ns.z;
          s.phase = ns.phase;
          s.color = ns.color;
          s.vx = 0;
          s.vy = 0;
          continue;
        }
      }

      // 2) تفاعل اللمس (النجوم تنجذب وتدور حول الإصبع)
      if (touch != null) {
        final tdx = touch.dx - sx;
        final tdy = touch.dy - sy;
        final tdist = sqrt(tdx * tdx + tdy * tdy) + 0.001;
        if (tdist < touchR) {
          final tp = (1.0 - tdist / touchR).clamp(0.0, 1.0).toDouble();
          s.x += (tdx / fov) * tp * 2.2 * dt * s.z;
          s.y += (tdy / fov) * tp * 2.2 * dt * s.z;
          final ttx = -tdy / tdist;
          final tty = tdx / tdist;
          s.x += ttx * tp * 1.1 * dt;
          s.y += tty * tp * 1.1 * dt;
        }
      }

      // إعادة تدوير لو خرج بره نطاق الشاشة بعيد جدًا
      if (sx < -w * 1.5 || sx > w * 2.5 || sy < -h * 1.5 || sy > h * 2.5) {
        if (s.z > 1.6) {
          final ns = _spawnStar();
          s.x = ns.x;
          s.y = ns.y;
          s.z = ns.z;
        }
      }
    }

    // تحديث وميض البلع
    for (var i = _flashes.length - 1; i >= 0; i--) {
      final f = _flashes[i];
      f.age += dt;
      if (f.age >= f.maxAge) _flashes.removeAt(i);
    }
  }

  @override
  void dispose() {
    _ticker.dispose();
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
          onPointerDown: (e) => setState(() => _touch = e.localPosition),
          onPointerMove: (e) => _touch = e.localPosition,
          onPointerUp: (_) => setState(() => _touch = null),
          onPointerCancel: (_) => setState(() => _touch = null),
          child: Stack(
            fit: StackFit.expand,
            children: [
              const DecoratedBox(
                decoration: BoxDecoration(
                  gradient: RadialGradient(
                    center: Alignment(0, -0.2),
                    radius: 1.6,
                    colors: [Color(0xFF0B1538), Color(0xFF040714), Color(0xFF000000)],
                  ),
                ),
              ),
              CustomPaint(
                painter: _SpacePainter(
                  stars: _stars,
                  flashes: _flashes,
                  time: _time,
                  touch: _touch,
                  repaint: _repaint,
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
  final List<_Flash> flashes;
  final double time;
  final Offset? touch;

  _SpacePainter({
    required this.stars,
    required this.flashes,
    required this.time,
    required this.touch,
    required Listenable repaint,
  }) : super(repaint: repaint);

  @override
  void paint(Canvas canvas, Size size) {
    final w = size.width;
    final h = size.height;
    final short = min(w, h);
    final cx = w / 2;
    final cy = h / 2;

    _paintNebula(canvas, size);
    _paintDistantStars(canvas, size);

    final bhX = w * 0.5;
    final bhY = h * 0.38;
    final bhR = short * 0.085;

    // نجوم خلف أفق الثقب
    _paintStars(canvas, size, behind: true, cx: cx, cy: cy, fov: short * 0.92, bhX: bhX, bhY: bhY, bhR: bhR);

    _paintBlackHole(canvas, size, bhX, bhY, bhR);

    // نجوم أمام الثقب
    _paintStars(canvas, size, behind: false, cx: cx, cy: cy, fov: short * 0.92, bhX: bhX, bhY: bhY, bhR: bhR);

    _paintFlashes(canvas);

    if (touch != null) {
      final tp = Paint()
        ..color = fade(kCyan, 0.25)
        ..maskFilter = const MaskFilter.blur(BlurStyle.normal, 18);
      canvas.drawCircle(touch!, short * 0.06, tp);
    }
  }

  void _paintNebula(Canvas canvas, Size size) {
    final w = size.width;
    final h = size.height;
    final pulse = (sin(time * 0.35) + 1) / 2;

    _nebulaBlob(canvas, Offset(w * 0.22, h * 0.22), w * 0.62, kPurple, 0.16 + pulse * 0.04);
    _nebulaBlob(canvas, Offset(w * 0.82, h * 0.48), w * 0.58, kCyan, 0.13 + (1 - pulse) * 0.04);
    _nebulaBlob(canvas, Offset(w * 0.55, h * 0.16), w * 0.46, kGold, 0.09);
    _nebulaBlob(canvas, Offset(w * 0.15, h * 0.72), w * 0.5, kRed, 0.08);
    _nebulaBlob(canvas, Offset(w * 0.85, h * 0.85), w * 0.52, Color(0xFF3B82F6), 0.12);
  }

  void _nebulaBlob(Canvas canvas, Offset c, double r, Color color, double alpha) {
    final rect = Rect.fromCircle(center: c, radius: r);
    final paint = Paint()
      ..shader = RadialGradient(
        colors: [
          fade(color, alpha),
          fade(color, alpha * 0.45),
          fade(color, 0.0),
        ],
        stops: const [0.0, 0.45, 1.0],
      ).createShader(rect);
    canvas.drawRect(rect, paint);
  }

  void _paintDistantStars(Canvas canvas, Size size) {
    // طبقة نجوم بعيدة ثابتة بلمعة خفيفة (عشان الفضاء يبقى غني)
    final rnd = Random(777);
    for (var i = 0; i < 140; i++) {
      final x = rnd.nextDouble() * size.width;
      final y = rnd.nextDouble() * size.height;
      final tw = (sin(time * (0.8 + rnd.nextDouble() * 1.6) + i * 1.7) + 1) / 2;
      final alpha = 0.18 + tw * 0.55;
      final r = 0.5 + rnd.nextDouble() * 0.9;
      final col = _palette[i % _palette.length];
      canvas.drawCircle(Offset(x, y), r, Paint()..color = fade(col, alpha));
    }
  }

  void _paintStars(
    Canvas canvas,
    Size size, {
    required bool behind,
    required double cx,
    required double cy,
    required double fov,
    required double bhX,
    required double bhY,
    required double bhR,
  }) {
    for (final s in stars) {
      if (s.z <= 0.05) continue;
      final scale = 1.0 / s.z;
      final sx = cx + s.x * fov * scale;
      final sy = cy + s.y * fov * scale;

      final dbh = sqrt(pow(sx - bhX, 2) + pow(sy - bhY, 2));
      final isBehindBh = dbh < bhR * 1.02;
      if (behind != isBehindBh) continue;

      final closeness = (1.0 - (s.z / 3.2)).clamp(0.0, 1.0).toDouble();
      final radius = 0.65 + closeness * 3.1;
      final twinkle = 0.82 + 0.18 * sin(time * 3.0 + s.phase);
      final alpha = ((0.28 + closeness * 0.72) * twinkle).clamp(0.0, 1.0).toDouble();

      // إذا كان النجم بعيد خلف الثقب الأسود وبداخل نصف قطر العدسة، نقرب مظهره كحلقة عدسية خفيفة
      double drawX = sx;
      double drawY = sy;
      double drawR = radius;
      if (isBehindBh) {
        final ang = atan2(sy - bhY, sx - bhX);
        drawX = bhX + cos(ang) * (bhR * 1.06);
        drawY = bhY + sin(ang) * (bhR * 1.06);
        drawR = radius * 0.8;
      }

      // ذيل حركة للنجوم القريبة جدًا (سرعة 3D واقعية)
      if (s.z < 0.55 && !isBehindBh) {
        final speedFactor = (0.55 - s.z) / 0.55;
        final dx = (sx - cx);
        final dy = (sy - cy);
        final len = sqrt(dx * dx + dy * dy) + 0.001;
        final ux = dx / len;
        final uy = dy / len;
        final streak = 10.0 + speedFactor * 26.0;
        final trailPaint = Paint()
          ..shader = LinearGradient(
            colors: [fade(s.color, alpha * 0.75), fade(s.color, 0.0)],
          ).createShader(Rect.fromPoints(Offset(drawX, drawY), Offset(drawX - ux * streak, drawY - uy * streak)))
          ..strokeWidth = drawR * 1.15
          ..strokeCap = StrokeCap.round;
        canvas.drawLine(
          Offset(drawX, drawY),
          Offset(drawX - ux * streak, drawY - uy * streak),
          trailPaint,
        );
      }

      // هالة حول النجوم القريبة واللامعة
      if (s.z < 0.95) {
        final glowA = (1.0 - s.z / 0.95).clamp(0.0, 1.0).toDouble();
        final glowPaint = Paint()
          ..color = fade(s.color, glowA * 0.45)
          ..maskFilter = MaskFilter.blur(BlurStyle.normal, 4 + drawR * 1.8);
        canvas.drawCircle(Offset(drawX, drawY), drawR * 2.1, glowPaint);
      }

      // قلب النجمة
      canvas.drawCircle(Offset(drawX, drawY), drawR, Paint()..color = fade(s.color, alpha));
      canvas.drawCircle(Offset(drawX, drawY), max(0.4, drawR * 0.45), Paint()..color = fade(Colors.white, alpha * 0.95));
    }
  }

  void _paintBlackHole(Canvas canvas, Size size, double cx, double cy, double r) {
    // هالة خارجية (عدسة جاذبية)
    final halo = Paint()
      ..shader = RadialGradient(
        colors: [
          fade(kCyan, 0.28),
          fade(kPurple, 0.14),
          fade(kGold, 0.05),
          fade(Colors.black, 0.0),
        ],
        stops: const [0.0, 0.45, 0.75, 1.0],
      ).createShader(Rect.fromCircle(center: Offset(cx, cy), radius: r * 3.4));
    canvas.drawCircle(Offset(cx, cy), r * 3.4, halo);

    // قرص التراكم (Accretion Disk) دوّار بألوان متعددة
    final diskR = r * 2.05;
    final diskRect = Rect.fromCircle(center: Offset(cx, cy), radius: diskR);
    final diskPaint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = r * 0.62
      ..shader = SweepGradient(
        transform: GradientRotation(time * 1.7),
        colors: [
          fade(kOrange, 0.0),
          fade(kGold, 0.75),
          fade(kWhite, 0.95),
          fade(kCyan, 0.85),
          fade(kPurple, 0.75),
          fade(kRed, 0.55),
          fade(kOrange, 0.0),
        ],
        stops: const [0.0, 0.16, 0.30, 0.46, 0.64, 0.82, 1.0],
      ).createShader(diskRect)
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, r * 0.26);
    canvas.drawArc(diskRect, 0, pi * 2, false, diskPaint);

    // حلقة داخلية سريعة الدوران
    final innerR = r * 1.38;
    final innerRect = Rect.fromCircle(center: Offset(cx, cy), radius: innerR);
    final innerPaint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = r * 0.16
      ..shader = SweepGradient(
        transform: GradientRotation(-time * 3.6),
        colors: [
          fade(kWhite, 0.9),
          fade(kCyan, 0.8),
          fade(kGold, 0.95),
          fade(kPurple, 0.7),
          fade(kWhite, 0.9),
        ],
      ).createShader(innerRect)
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, r * 0.09);
    canvas.drawArc(innerRect, 0, pi * 2, false, innerPaint);

    // حلقة الفوتون الرفيعة اللامعة
    final photon = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = r * 0.085
      ..color = fade(kWhite, 0.9)
      ..maskFilter = MaskFilter.blur(BlurStyle.normal, r * 0.06);
    canvas.drawCircle(Offset(cx, cy), r * 1.04, photon);

    // أفق الحدث (أسود مطلق)
    canvas.drawCircle(Offset(cx, cy), r, Paint()..color = Colors.black);
    canvas.drawCircle(
      Offset(cx, cy),
      r * 0.96,
      Paint()
        ..shader = RadialGradient(
          colors: [Colors.black, Color(0xFF02040A)],
        ).createShader(Rect.fromCircle(center: Offset(cx, cy), radius: r)),
    );

    // جزيئات / غبار يدور حول الثقب
    for (var i = 0; i < 14; i++) {
      final baseAng = time * (1.4 + (i % 3) * 0.5) + i * (pi * 2 / 14);
      final radius = r * (1.65 + 0.42 * sin(baseAng * 2 + i * 1.3));
      final px = cx + cos(baseAng) * radius;
      final py = cy + sin(baseAng) * radius * 0.82;
      final hue = (i * 36 + time * 70) % 360;
      final c = HSVColor.fromAHSV(1, hue, 0.78, 1).toColor();
      final p = Paint()
        ..color = fade(c, 0.85)
        ..maskFilter = const MaskFilter.blur(BlurStyle.normal, 2.5);
      canvas.drawCircle(Offset(px, py), r * 0.055, p);
    }
  }

  void _paintFlashes(Canvas canvas) {
    for (final f in flashes) {
      final t = (f.age / f.maxAge).clamp(0.0, 1.0).toDouble();
      final alpha = (1.0 - t) * 0.9;
      final r = f.maxR * (0.25 + t * 0.95);
      final ring = Paint()
        ..style = PaintingStyle.stroke
        ..strokeWidth = 2.2 * (1 - t) + 0.6
        ..color = fade(f.color, alpha)
        ..maskFilter = const MaskFilter.blur(BlurStyle.normal, 4);
      canvas.drawCircle(Offset(f.x, f.y), r, ring);
      final core = Paint()..color = fade(Colors.white, alpha * 0.8);
      canvas.drawCircle(Offset(f.x, f.y), max(1.0, r * 0.25), core);
    }
  }

  @override
  bool shouldRepaint(covariant _SpacePainter old) => true;
}
<<<END>>>

<<<FILE:neon_btn.dart>>>
import 'dart:math';
import 'package:flutter/material.dart';
import 'app_theme.dart';

class NeonBtn extends StatefulWidget {
  final Color color;
  final VoidCallback onTap;
  final Widget child;
  final bool pulse;
  const NeonBtn({
    super.key,
    required this.color,
    required this.onTap,
    required this.child,
    this.pulse = false,
  });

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
    _colorCtrl = AnimationController(vsync: this, duration: const Duration(seconds: 6))..repeat();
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
        final baseHsv = HSVColor.fromColor(widget.color);
        final shift = sin(t * pi * 2) * 32.0;
        final hue = (baseHsv.hue + shift + 360) % 360;
        final dynamicColor = HSVColor.fromAHSV(
          1,
          hue,
          baseHsv.saturation.clamp(0.65, 0.85),
          baseHsv.value,
        ).toColor();

        final scale = (widget.pulse ? 1.0 + _pulseCtrl.value * 0.035 : 1.0) * (_pressed ? 0.94 : 1.0);

        return Transform.scale(
          scale: scale,
          child: GestureDetector(
            behavior: HitTestBehavior.opaque,
            onTapDown: (_) => setState(() => _pressed = true),
            onTapUp: (_) {
              setState(() => _pressed = false);
              widget.onTap();
            },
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
                      style: const TextStyle(
                        color: kWhite,
                        fontWeight: FontWeight.bold,
                        fontSize: 15,
                      ),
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
      ..moveTo(c, 0)
      ..lineTo(s.width, 0)
      ..lineTo(s.width, s.height - c)
      ..lineTo(s.width - c, s.height)
      ..lineTo(0, s.height)
      ..lineTo(0, c)
      ..close();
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
      ..moveTo(c, 0)
      ..lineTo(s.width, 0)
      ..lineTo(s.width, s.height - c)
      ..lineTo(s.width - c, s.height)
      ..lineTo(0, s.height)
      ..lineTo(0, c)
      ..close();
  }

  @override
  void paint(Canvas canvas, Size size) {
    final path = _path(size);
    final rect = Offset.zero & size;
    final hsv = HSVColor.fromColor(color);
    final secHue = (hsv.hue + 85) % 360;
    final secondary = HSVColor.fromAHSV(1, secHue, hsv.saturation, hsv.value).toColor();

    // إزاحة ظل 3D خفيفة عند الضغط
    final offset = pressed ? const Offset(0, 1.5) : const Offset(0, 3.0);
    final shadowPath = path.shift(offset);
    canvas.drawPath(
      shadowPath,
      Paint()
        ..color = fade(color, pressed ? 0.55 : 0.35)
        ..maskFilter = MaskFilter.blur(BlurStyle.normal, pressed ? 12 : 16),
    );

    // تعبئة متدرجة
    final fill = Paint()
      ..shader = LinearGradient(
        begin: Alignment.topLeft,
        end: Alignment.bottomRight,
        colors: [
          fade(color, pressed ? 0.45 : 0.30),
          fade(kPanel, 0.92),
          fade(secondary, pressed ? 0.40 : 0.18),
        ],
      ).createShader(rect);
    canvas.drawPath(path, fill);

    // لمعة علوية 3D
    final highlight = Paint()
      ..shader = LinearGradient(
        begin: Alignment.topCenter,
        end: Alignment.bottomCenter,
        colors: [fade(Colors.white, pressed ? 0.18 : 0.12), fade(Colors.white, 0.0)],
        stops: const [0.0, 0.5],
      ).createShader(rect);
    canvas.drawPath(path, highlight);

    // إطار متوهج
    final borderCol = Color.lerp(color, kWhite, pressed ? 0.65 : 0.22) ?? color;
    final border = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = pressed ? 2.4 : 1.6
      ..color = fade(borderCol, pressed ? 1.0 : 0.88);
    canvas.drawPath(path, border);
  }

  @override
  bool shouldRepaint(covariant _BtnPainter old) =>
      old.color != color || old.pressed != pressed || old.pulse != pulse;
}
<<<END>>>

<<<FILE:animated_brand.dart>>>
import 'dart:math';
import 'package:flutter/material.dart';
import 'app_theme.dart';

class AnimatedBrand extends StatefulWidget {
  const AnimatedBrand({super.key});
  @override
  State<AnimatedBrand> createState() => _AnimatedBrandState();
}

class _AnimatedBrandState extends State<AnimatedBrand>
    with SingleTickerProviderStateMixin {
  late final AnimationController _ctrl;

  @override
  void initState() {
    super.initState();
    _ctrl = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 6),
    )..repeat();
  }

  @override
  void dispose() {
    _ctrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _ctrl,
      builder: (_, __) {
        final t = _ctrl.value;
        final wave = sin(t * pi * 2);
        final bobJessi = wave * 7.0;
        final bobMido = -wave * 5.0;
        final swap = (wave + 1) / 2;

        final paletteA = <Color>[kCyan, kPurple, kGreen, kGold, kOrange];
        final paletteB = <Color>[kGold, kRed, kPurple, kCyan, kGreen];

        final jessiColors = List.generate(
          paletteA.length,
          (i) => Color.lerp(paletteA[i], paletteB[i], swap)!,
        );
        final midoColors = List.generate(
          paletteB.length,
          (i) => Color.lerp(paletteB[i], paletteA[i], swap)!,
        );

        return Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Transform.translate(
              offset: Offset(0, bobJessi),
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
                    fontSize: 46,
                    fontWeight: FontWeight.w900,
                    letterSpacing: 4,
                    shadows: [
                      Shadow(color: kCyan, blurRadius: 22),
                      Shadow(color: kPurple, blurRadius: 14),
                    ],
                  ),
                ),
              ),
            ),
            const SizedBox(height: 2),
            Transform.translate(
              offset: Offset(0, bobMido),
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
                    letterSpacing: 2.5,
                    shadows: [Shadow(color: kGold, blurRadius: 12)],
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
<<<END>>>
<<<FILE:screens/home_screen.dart>>>
import 'dart:io';
import 'dart:math';
import 'package:file_picker/file_picker.dart';
import 'package:flutter/material.dart';
import 'package:image/image.dart' as img;
import 'package:open_filex/open_filex.dart';
import 'package:path/path.dart' as p;
import '../animated_brand.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';
import 'audio_screen.dart';
import 'code_screen.dart';
import 'editor_screen.dart';
import 'image_screen.dart';
import 'projects_screen.dart';
import 'record_screen.dart';
import 'video_screen.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});
  @override
  State<HomeScreen> createState() => _HomeState();
}

class _HomeState extends State<HomeScreen> {
  List<Note> notes = [];
  List<Project> projects = [];
  bool loading = true;
  bool favOnly = false;
  String? _projectFilter;
  final searchCtrl = TextEditingController();

  @override
  void initState() {
    super.initState();
    _refresh();
  }

  Future<void> _refresh() async {
    final list = await loadAll();
    final projs = await loadProjects();
    if (!mounted) return;
    setState(() {
      notes = list;
      projects = projs;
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
      if (_projectFilter != null && n.projectId != _projectFilter) return false;
      if (q.isEmpty) return true;
      return (n.title + n.body + (n.orig ?? '') + n.type)
          .toLowerCase()
          .contains(q);
    }).toList();
    l.sort((a, b) => b.mod.compareTo(a.mod));
    return l;
  }

  Future<void> _makeThumb(String absPath) async {
    try {
      final bytes = await File(absPath).readAsBytes();
      final decoded = img.decodeImage(bytes);
      if (decoded == null) return;
      final targetW = min(240, decoded.width);
      if (targetW <= 0) return;
      final thumb = img.copyResize(decoded, width: targetW);
      final jpg = img.encodeJpg(thumb, quality: 75);
      await File('${absPath}_thumb.jpg').writeAsBytes(jpg, flush: true);
    } catch (_) {}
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
      } else if (type == 'video') {
        ft = FileType.video;
        folder = 'videos';
      } else if (type == 'doc') {
        ft = FileType.custom;
        allowed = ['pdf', 'doc', 'docx', 'txt', 'ppt', 'pptx', 'xls', 'xlsx'];
        folder = 'documents';
        multi = true;
      } else if (type == 'files') {
        ft = FileType.any;
        folder = 'files';
        multi = true;
      }

      List<PlatformFile> files = [];
      if (multi) {
        files = await FilePicker.pickFiles(
          type: ft,
          allowedExtensions: allowed,
        );
      } else {
        final PlatformFile? single = await FilePicker.pickFile(
          type: ft,
          allowedExtensions: allowed,
        );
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
        final storedType = type == 'doc'
            ? 'document'
            : type == 'files'
                ? 'file'
                : type;

        if (storedType == 'image') {
          final abs = await resolvePath(rel);
          await _makeThumb(abs);
        }

        list.insert(
          0,
          Note(
            id: '${now.microsecondsSinceEpoch}_${f.name.hashCode}',
            title: p.basenameWithoutExtension(f.name),
            body: f.name,
            type: storedType,
            path: rel,
            ext: p.extension(f.name).replaceFirst('.', '').toLowerCase(),
            orig: f.name,
            size: sz,
            projectId: _projectFilter,
            created: now,
            mod: now,
          ),
        );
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
      await Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => EditorScreen(existing: n)),
      );
      _refresh();
    } else if (n.type == 'image') {
      await Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => ImageScreen(note: n)),
      );
      _refresh();
    } else if (n.type == 'audio') {
      await Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => AudioScreen(note: n)),
      );
      _refresh();
    } else if (n.type == 'video') {
      await Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => VideoScreen(note: n)),
      );
      _refresh();
    } else if (n.type == 'code') {
      await Navigator.push(
        context,
        MaterialPageRoute(builder: (_) => CodeScreen(note: n)),
      );
      _refresh();
    } else {
      final abs = await resolvePath(n.path);
      if (!File(abs).existsSync()) {
        if (!mounted) return;
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('الملف غير موجود')),
        );
        return;
      }
      final r = await OpenFilex.open(abs);
      if (r.type != ResultType.done && mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text(
              r.message.isEmpty
                  ? 'لا يوجد تطبيق مناسب لفتح الملف'
                  : r.message,
            ),
          ),
        );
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
        content: const Text(
          'هل تريد حذف هذا العنصر؟',
          style: TextStyle(color: Colors.white70),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(c, false),
            child: const Text('إلغاء', style: TextStyle(color: kCyan)),
          ),
          TextButton(
            onPressed: () => Navigator.pop(c, true),
            child: const Text('حذف', style: TextStyle(color: kRed)),
          ),
        ],
      ),
    );
    if (ok != true) return;
    await deleteAttachment(n.path);
    final list = notes.where((x) => x.id != n.id).toList();
    await saveAll(list);
    if (mounted) setState(() => notes = list);
  }

  Future<void> _moveToProject(Note n) async {
    final chosen = await showModalBottomSheet<String?>(
      context: context,
      backgroundColor: kPanel,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(22)),
      ),
      builder: (sheet) => SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'إضافة إلى مشروع',
                style: TextStyle(
                  color: kWhite,
                  fontSize: 18,
                  fontWeight: FontWeight.bold,
                ),
              ),
              const SizedBox(height: 12),
              ListTile(
                leading: const Icon(Icons.folder_off_outlined, color: Colors.white60),
                title: const Text('بدون مشروع', style: TextStyle(color: kWhite)),
                onTap: () => Navigator.pop(sheet, '__none__'),
              ),
              if (projects.isNotEmpty)
                ...projects.map(
                  (pr) => ListTile(
                    leading: Icon(Icons.folder, color: hexColor(pr.color)),
                    title: Text(pr.name, style: const TextStyle(color: kWhite)),
                    onTap: () => Navigator.pop(sheet, pr.id),
                  ),
                ),
            ],
          ),
        ),
      ),
    );
    if (chosen == null) return;
    final pid = chosen == '__none__' ? null : chosen;
    final upd = n.cp(pid: pid);
    final list = notes.map((x) => x.id == n.id ? upd : x).toList();
    await saveAll(list);
    if (mounted) setState(() => notes = list);
  }

  Future<void> _openProjects() async {
    await Navigator.push(
      context,
      MaterialPageRoute(builder: (_) => const ProjectsScreen()),
    );
    _refresh();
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
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(18),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'ماذا تريد أن تفعل؟',
                style: TextStyle(
                  fontSize: 20,
                  fontWeight: FontWeight.bold,
                  color: kWhite,
                ),
              ),
              const SizedBox(height: 14),
              _addOpt('أضف نص', Icons.edit_note, kGreen, () {
                Navigator.pop(sheet);
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => const EditorScreen()),
                );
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
              _addOpt('أضف فيديو', Icons.movie_outlined, kOrange, () {
                Navigator.pop(sheet);
                _pick('video');
              }),
              _addOpt('أضف مستند', Icons.description_outlined, kGold, () {
                Navigator.pop(sheet);
                _pick('doc');
              }),
              _addOpt('أضف ملفات', Icons.folder_outlined, kOrange, () {
                Navigator.pop(sheet);
                _pick('files');
              }),
              _addOpt('أضف كود', Icons.code, kGreen, () {
                Navigator.pop(sheet);
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => const CodeScreen()),
                );
                _refresh();
              }),
              _addOpt('تسجيل صوتي', Icons.mic, kRed, () {
                Navigator.pop(sheet);
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => const RecordScreen()),
                );
                _refresh();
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
        height: 58,
        child: NeonBtn(
          color: color,
          onTap: onTap,
          child: Row(
            children: [
              Icon(icon, color: color, size: 26),
              const SizedBox(width: 14),
              Text(
                label,
                style: const TextStyle(
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                  color: kWhite,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _imageThumb(Note n) {
    return FutureBuilder<String>(
      future: resolvePath(n.path),
      builder: (_, snap) {
        final abs = snap.data ?? '';
        if (abs.isEmpty) return const Icon(Icons.image_outlined, color: kCyan);
        final thumb = File('${abs}_thumb.jpg');
        if (thumb.existsSync()) {
          return ClipRRect(
            borderRadius: BorderRadius.circular(8),
            child: Image.file(
              thumb,
              width: 44,
              height: 44,
              fit: BoxFit.cover,
            ),
          );
        }
        return const Icon(Icons.image_outlined, color: kCyan);
      },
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
              const SizedBox(height: 10),
              const AnimatedBrand(),
              const SizedBox(height: 6),
              Text(
                'مساحتك الخاصة للأفكار',
                style: TextStyle(color: fade(kWhite, 0.55), fontSize: 13),
              ),
              const SizedBox(height: 12),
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
                padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                child: Row(
                  children: [
                    IconButton(
                      onPressed: () => setState(() => favOnly = !favOnly),
                      icon: Icon(
                        favOnly ? Icons.favorite : Icons.favorite_border,
                        color: kRed,
                      ),
                    ),
                    IconButton(
                      onPressed: _openProjects,
                      icon: const Icon(Icons.folder_special, color: kGold),
                      tooltip: 'المشاريع',
                    ),
                    if (_projectFilter != null)
                      Chip(
                        backgroundColor: fade(kCyan, 0.2),
                        label: Text(
                          projects
                                  .where((pr) => pr.id == _projectFilter)
                                  .map((pr) => pr.name)
                                  .firstOrNull ??
                              'مشروع',
                          style: const TextStyle(color: kWhite, fontSize: 12),
                        ),
                        onDeleted: () => setState(() => _projectFilter = null),
                      ),
                    const Spacer(),
                    Text(
                      '${list.length} عنصر',
                      style: TextStyle(color: fade(kWhite, 0.55), fontSize: 12),
                    ),
                  ],
                ),
              ),
              Expanded(
                child: loading
                    ? const Center(child: CircularProgressIndicator(color: kCyan))
                    : list.isEmpty
                        ? Center(
                            child: Text(
                              'ابدأ بإضافة أول ملاحظة',
                              style: TextStyle(color: fade(kWhite, 0.55)),
                            ),
                          )
                        : ListView.builder(
                            padding: const EdgeInsets.fromLTRB(14, 4, 14, 110),
                            itemCount: list.length,
                            itemBuilder: (_, i) {
                              final n = list[i];
                              final color = colorForType(n.type);
                              final icon = iconForType(n.type);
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
                                    width: 44,
                                    height: 44,
                                    decoration: BoxDecoration(
                                      color: fade(color, 0.15),
                                      borderRadius: BorderRadius.circular(10),
                                      border: Border.all(color: fade(color, 0.5)),
                                    ),
                                    alignment: Alignment.center,
                                    child: n.type == 'image'
                                        ? _imageThumb(n)
                                        : Icon(
                                            n.fav ? Icons.favorite : icon,
                                            color: n.fav ? kRed : color,
                                          ),
                                  ),
                                  title: Text(
                                    n.title.isEmpty ? 'بدون عنوان' : n.title,
                                    style: const TextStyle(
                                      color: kWhite,
                                      fontWeight: FontWeight.bold,
                                    ),
                                    maxLines: 1,
                                    overflow: TextOverflow.ellipsis,
                                  ),
                                  subtitle: Text(
                                    n.type == 'text'
                                        ? (n.body.isEmpty ? 'فارغة' : n.body)
                                        : (n.orig ?? n.displayExt),
                                    style: TextStyle(
                                      color: fade(kWhite, 0.55),
                                      fontSize: 12,
                                    ),
                                    maxLines: 1,
                                    overflow: TextOverflow.ellipsis,
                                  ),
                                  trailing: PopupMenuButton<String>(
                                    icon: const Icon(Icons.more_vert,
                                        color: Colors.white70),
                                    color: kPanel,
                                    onSelected: (v) {
                                      if (v == 'fav') _toggleFav(n);
                                      else if (v == 'proj') _moveToProject(n);
                                      else if (v == 'del') _delete(n);
                                    },
                                    itemBuilder: (_) => [
                                      PopupMenuItem(
                                        value: 'fav',
                                        child: Text(
                                          n.fav
                                              ? 'إزالة من المفضلة'
                                              : 'إضافة للمفضلة',
                                        ),
                                      ),
                                      const PopupMenuItem(
                                        value: 'proj',
                                        child: Text('إضافة إلى مشروع'),
                                      ),
                                      const PopupMenuItem(
                                        value: 'del',
                                        child: Text('حذف',
                                            style: TextStyle(color: kRed)),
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
        width: 70,
        height: 70,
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
<<<END>>>

<<<FILE:screens/editor_screen.dart>>>
import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class _Burst {
  Offset pos;
  Color color;
  double age = 0;
  final double maxAge = 0.65;
  _Burst(this.pos, this.color);
}

class EditorScreen extends StatefulWidget {
  final Note? existing;
  const EditorScreen({super.key, this.existing});
  @override
  State<EditorScreen> createState() => _EditorScreenState();
}

class _EditorScreenState extends State<EditorScreen>
    with WidgetsBindingObserver, TickerProviderStateMixin {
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

  TextEditingController? _activeCtrl;
  bool _kbVisible = false;
  bool _kbEnglish = false;
  bool _kbSymbols = false;

  late final AnimationController _kbCtrl;
  final List<_Burst> _bursts = [];
  double _kbTime = 0;

  late final AnimationController _flashCtrl;
  Color _flashColor = kCyan;
  Offset? _lastKeyPos;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
    final now = DateTime.now();
    note = widget.existing ??
        Note(
          id: '${now.microsecondsSinceEpoch}',
          created: now,
          mod: now,
          type: 'text',
        );
    titleCtrl = TextEditingController(text: note.title);
    bodyCtrl = TextEditingController(text: note.body);
    titleCtrl.addListener(_changed);
    bodyCtrl.addListener(_changed);
    _activeCtrl = bodyCtrl;

    _kbCtrl = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 10),
    )..repeat();
    _kbCtrl.addListener(() {
      if (!mounted) return;
      setState(() {
        _kbTime = _kbCtrl.value * 10;
        for (var i = _bursts.length - 1; i >= 0; i--) {
          _bursts[i].age += 0.016;
          if (_bursts[i].age >= _bursts[i].maxAge) {
            _bursts.removeAt(i);
          }
        }
      });
    });

    _flashCtrl = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 650),
    );
  }

  void _changed() {
    _rev++;
    if (mounted) {
      setState(() {
        _status = 'جارٍ الحفظ...';
        _statusColor = kGold;
      });
    }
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
        if (i < 0) {
          all.insert(0, snap);
        } else {
          all[i] = snap;
        }
        await saveAll(all);
        if (target > _savedRev) _savedRev = target;
      });
      _chain = task.catchError((_) {});
      try {
        await task;
      } catch (_) {
        if (mounted) {
          setState(() {
            _status = 'فشل الحفظ';
            _statusColor = kRed;
          });
        }
        return;
      }
    }
    if (mounted) {
      setState(() {
        _status = 'تم الحفظ';
        _statusColor = kGreen;
      });
    }
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.inactive ||
        state == AppLifecycleState.paused) {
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

  void _triggerFlash(Color c) {
    _flashColor = c;
    _flashCtrl.forward(from: 0);
  }

  void _insertText(String ch) {
    final ctrl = _activeCtrl ?? bodyCtrl;
    final text = ctrl.text;
    final sel = ctrl.selection;
    if (sel.isValid && sel.start >= 0 && sel.end >= 0) {
      final start = sel.start;
      final end = sel.end;
      final newText = text.replaceRange(start, end, ch);
      ctrl.value = TextEditingValue(
        text: newText,
        selection: TextSelection.collapsed(offset: start + ch.length),
      );
    } else {
      final newText = text + ch;
      ctrl.value = TextEditingValue(
        text: newText,
        selection: TextSelection.collapsed(offset: newText.length),
      );
    }
  }

  void _backspace() {
    final ctrl = _activeCtrl ?? bodyCtrl;
    final text = ctrl.text;
    final sel = ctrl.selection;
    if (sel.isValid && sel.start > 0) {
      final start = sel.start;
      final end = sel.end;
      if (start != end) {
        final newText = text.replaceRange(start, end, '');
        ctrl.value = TextEditingValue(
          text: newText,
          selection: TextSelection.collapsed(offset: start),
        );
      } else {
        final cut = start - 1;
        final newText = text.replaceRange(cut, start, '');
        ctrl.value = TextEditingValue(
          text: newText,
          selection: TextSelection.collapsed(offset: cut),
        );
      }
    } else if (!sel.isValid && text.isNotEmpty) {
      final newText = text.substring(0, text.length - 1);
      ctrl.value = TextEditingValue(
        text: newText,
        selection: TextSelection.collapsed(offset: newText.length),
      );
    }
  }

  void _onKeyTap(String ch, Offset pos) {
    if (ch == '__BACK__') {
      _backspace();
    } else if (ch == '__ENTER__') {
      _insertText('\n');
    } else {
      _insertText(ch);
    }
    final hue = (_kbTime * 60 + _bursts.length * 47 + pos.dx) % 360;
    final burstColor = HSVColor.fromAHSV(1, hue, 0.8, 1).toColor();
    setState(() {
      _lastKeyPos = pos;
      if (_bursts.length > 35) _bursts.removeAt(0);
      _bursts.add(_Burst(pos, burstColor));
    });
  }

  String _beautify(String input) {
    if (input.trim().isEmpty) return input;
    var s = input.replaceAll(RegExp(r'[ \t]+'), ' ');
    s = s.replaceAll(RegExp(r'\s+([،,.!?;:])'), r'$1');
    s = s.replaceAll(RegExp(r'([،,.!?;:])(?=[^\s\n])'), r'$1 ');
    final lines = s.split('\n').map((l) => l.trim()).toList();
    final out = <String>[];
    var emptyStreak = 0;
    for (var line in lines) {
      if (line.isEmpty) {
        emptyStreak++;
        if (emptyStreak <= 1) out.add('');
      } else {
        emptyStreak = 0;
        final first = line[0];
        if (RegExp(r'[a-z]').hasMatch(first)) {
          line = first.toUpperCase() + line.substring(1);
        }
        out.add(line);
      }
    }
    return out.join('\n').trim();
  }

  void _applyBeautify() {
    final ctrl = _activeCtrl ?? bodyCtrl;
    final newText = _beautify(ctrl.text);
    ctrl.value = TextEditingValue(
      text: newText,
      selection: TextSelection.collapsed(offset: newText.length),
    );
    _triggerFlash(kGold);
    _changed();
  }

  Future<void> _saveAsCodeFile() async {
    final text = (_activeCtrl ?? bodyCtrl).text;
    if (text.trim().isEmpty) return;
    final ext = detectLangExt(text);
    final rel = await saveCodeAsFile(text, ext);
    final now = DateTime.now();
    final codeNote = Note(
      id: '${now.microsecondsSinceEpoch}_code',
      title: titleCtrl.text.isEmpty ? 'كود .$ext' : titleCtrl.text,
      body: text,
      type: 'code',
      path: rel,
      ext: ext,
      orig: 'code.$ext',
      size: text.length,
      created: now,
      mod: now,
    );
    final all = await loadAll();
    all.insert(0, codeNote);
    await saveAll(all);
    _triggerFlash(kGreen);
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('تم حفظ الكود كملف .$ext')),
      );
    }
  }

  void _suggest(String prefix, String suffix, {bool newline = false}) {
    final ctrl = _activeCtrl ?? bodyCtrl;
    final sel = ctrl.selection;
    final text = ctrl.text;
    final insert = '$prefix${sel.isValid ? '' : ''}$suffix';
    if (sel.isValid && sel.start >= 0 && sel.end >= 0) {
      final newText = text.replaceRange(sel.start, sel.end, insert);
      final cursor = sel.start + prefix.length;
      ctrl.value = TextEditingValue(
        text: newText,
        selection: TextSelection.collapsed(offset: cursor),
      );
    } else {
      ctrl.text = text + insert;
    }
    _triggerFlash(kPurple);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    _debounce?.cancel();
    titleCtrl.dispose();
    bodyCtrl.dispose();
    _kbCtrl.dispose();
    _flashCtrl.dispose();
    super.dispose();
  }

  List<String> get _kbKeys {
    if (_kbEnglish) {
      if (_kbSymbols) {
        return [
          '1','2','3','4','5','6','7','8','9','0',
          '!','@','#','\$','%','^','&','*','(',')',
          '-','_','=','+','[',']','{','}',';',':',
          "'",'"',',','.','?','/','\\','|','<','>',
        ];
      }
      return [
        'q','w','e','r','t','y','u','i','o','p',
        'a','s','d','f','g','h','j','k','l',
        'z','x','c','v','b','n','m',
      ];
    }
    if (_kbSymbols) {
      return [
        '١','٢','٣','٤','٥','٦','٧','٨','٩','٠',
        '!','@','#','\$','%','^','&','*','(',')',
        '-','_','=','+','[',']','{','}','؛',':',
        "'",'"','،','.','؟','/','\\','|','<','>',
      ];
    }
    return [
      'ض','ص','ث','ق','ف','غ','ع','ه','خ','ح',
      'ش','س','ي','ب','ل','ا','ت','ن','م','ك',
      'ظ','ط','ذ','د','ز','ر','و','ى','ة','ء',
      'أ','إ','آ','ؤ','ئ','لا','لأ','لإ','لآ',
    ];
  }

  @override
  Widget build(BuildContext context) {
    final kbHeight = _kbVisible ? 248.0 : 0.0;
    return PopScope(
      canPop: false,
      onPopInvokedWithResult: (didPop, _) {
        if (!didPop) _finish();
      },
      child: Scaffold(
        resizeToAvoidBottomInset: false,
        body: SpaceBg(
          child: SafeArea(
            child: Column(
              children: [
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 4),
                  child: Row(
                    children: [
                      IconButton(
                        onPressed: _finish,
                        icon: const Icon(Icons.arrow_back, color: kWhite),
                      ),
                      const Expanded(
                        child: Text(
                          'محرر الملاحظات',
                          textAlign: TextAlign.center,
                          style: TextStyle(
                            fontSize: 17,
                            fontWeight: FontWeight.bold,
                            color: kWhite,
                          ),
                        ),
                      ),
                      IconButton(
                        onPressed: () {
                          setState(() {
                            note = note.cp(f: !note.fav);
                          });
                          _changed();
                        },
                        icon: Icon(
                          note.fav ? Icons.favorite : Icons.favorite_border,
                          color: note.fav ? kRed : kWhite,
                        ),
                      ),
                      IconButton(
                        onPressed: () {
                          _rev++;
                          _flush();
                          _triggerFlash(kCyan);
                        },
                        icon: const Icon(Icons.check_circle_outline, color: kGreen),
                      ),
                    ],
                  ),
                ),
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 16),
                  child: TextField(
                    controller: titleCtrl,
                    keyboardType: TextInputType.none,
                    onTap: () {
                      setState(() {
                        _activeCtrl = titleCtrl;
                        _kbVisible = true;
                      });
                    },
                    style: const TextStyle(
                      color: kWhite,
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                    ),
                    decoration: InputDecoration(
                      hintText: 'أضف عنوان...',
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
                const SizedBox(height: 6),
                SizedBox(
                  height: 38,
                  child: ListView(
                    scrollDirection: Axis.horizontal,
                    padding: const EdgeInsets.symmetric(horizontal: 14),
                    children: [
                      _chip('مظبط الكلام', Icons.auto_fix_high, kGold, _applyBeautify),
                      _chip('عنوان', Icons.title, kCyan, () => _suggest('# ', '')),
                      _chip('نقاط', Icons.format_list_bulleted, kGreen, () => _suggest('• ', '')),
                      _chip('اقتباس', Icons.format_quote, kPurple, () => _suggest('> ', '')),
                      _chip('فاصل', Icons.horizontal_rule, kOrange, () => _suggest('\n---\n', '')),
                      _chip('تاريخ', Icons.calendar_today, kCyan, () {
                        final now = DateTime.now();
                        final d =
                            '${now.year}/${now.month.toString().padLeft(2, '0')}/${now.day.toString().padLeft(2, '0')}';
                        _suggest('[$d] ', '');
                      }),
                      _chip('حفظ ككود', Icons.code, kGreen, _saveAsCodeFile),
                    ],
                  ),
                ),
                const SizedBox(height: 4),
                Expanded(
                  child: Padding(
                    padding: const EdgeInsets.symmetric(horizontal: 16),
                    child: AnimatedBuilder(
                      animation: _flashCtrl,
                      builder: (_, child) {
                        final flash = (1 - _flashCtrl.value).clamp(0.0, 1.0);
                        return Container(
                          decoration: BoxDecoration(
                            color: Color.lerp(
                              fade(kPanel, 0.75),
                              fade(_flashColor, 0.28),
                              flash,
                            ),
                            borderRadius: BorderRadius.circular(16),
                            border: Border.all(
                              color: Color.lerp(
                                fade(kCyan, 0.4),
                                _flashColor,
                                flash,
                              )!,
                              width: 1.2 + flash * 1.4,
                            ),
                          ),
                          child: child,
                        );
                      },
                      child: TextField(
                        controller: bodyCtrl,
                        maxLines: null,
                        expands: true,
                        textAlignVertical: TextAlignVertical.top,
                        keyboardType: TextInputType.none,
                        onTap: () {
                          setState(() {
                            _activeCtrl = bodyCtrl;
                            _kbVisible = true;
                          });
                        },
                        cursorColor: kCyan,
                        style: const TextStyle(
                          color: kWhite,
                          fontSize: 16,
                          height: 1.6,
                        ),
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
                  padding: const EdgeInsets.fromLTRB(12, 6, 12, 4),
                  child: Row(
                    children: [
                      Icon(Icons.cloud_done_outlined,
                          color: _statusColor, size: 18),
                      const SizedBox(width: 6),
                      Text(
                        _status,
                        style: TextStyle(
                          color: _statusColor,
                          fontSize: 12,
                          fontWeight: FontWeight.w600,
                        ),
                      ),
                      const Spacer(),
                      IconButton(
                        onPressed: () {
                          setState(() => _kbVisible = !_kbVisible);
                        },
                        icon: Icon(
                          _kbVisible ? Icons.keyboard_hide : Icons.keyboard,
                          color: kCyan,
                        ),
                      ),
                      IconButton(
                        onPressed: () {
                          _triggerFlash(kRed);
                        },
                        icon: const Icon(Icons.color_lens_outlined, color: kGold),
                      ),
                      SizedBox(
                        height: 42,
                        child: NeonBtn(
                          color: kGreen,
                          onTap: _finish,
                          child: const Text('حفظ'),
                        ),
                      ),
                    ],
                  ),
                ),
                if (_kbVisible)
                  SizedBox(
                    height: kbHeight,
                    child: _NeonKeyboard(
                      keys: _kbKeys,
                      time: _kbTime,
                      bursts: _bursts,
                      english: _kbEnglish,
                      symbols: _kbSymbols,
                      onTapKey: _onKeyTap,
                      onToggleLang: () => setState(() {
                        _kbEnglish = !_kbEnglish;
                        _kbSymbols = false;
                      }),
                      onToggleSymbols: () => setState(() {
                        _kbSymbols = !_kbSymbols;
                      }),
                    ),
                  ),
              ],
            ),
          ),
        ),
      ),
    );
  }

  Widget _chip(String label, IconData icon, Color color, VoidCallback onTap) {
    return Padding(
      padding: const EdgeInsets.only(left: 8),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(10),
        child: Container(
          padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 6),
          decoration: BoxDecoration(
            color: fade(kPanel, 0.85),
            borderRadius: BorderRadius.circular(10),
            border: Border.all(color: fade(color, 0.55)),
          ),
          child: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(icon, size: 15, color: color),
              const SizedBox(width: 5),
              Text(
                label,
                style: const TextStyle(
                  color: kWhite,
                  fontSize: 12,
                  fontWeight: FontWeight.w600,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class _NeonKeyboard extends StatelessWidget {
  final List<String> keys;
  final double time;
  final List<_Burst> bursts;
  final bool english;
  final bool symbols;
  final void Function(String ch, Offset pos) onTapKey;
  final VoidCallback onToggleLang;
  final VoidCallback onToggleSymbols;

  const _NeonKeyboard({
    required this.keys,
    required this.time,
    required this.bursts,
    required this.english,
    required this.symbols,
    required this.onTapKey,
    required this.onToggleLang,
    required this.onToggleSymbols,
  });

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (_, constraints) {
        final w = constraints.maxWidth;
        final h = constraints.maxHeight;
        return Stack(
          children: [
            Positioned.fill(
              child: CustomPaint(
                painter: _KbBgPainter(time, bursts),
              ),
            ),
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 4),
              child: Column(
                children: [
                  Expanded(
                    flex: 6,
                    child: SingleChildScrollView(
                      child: Wrap(
                        alignment: WrapAlignment.center,
                        spacing: 5,
                        runSpacing: 5,
                        children: keys.map((k) {
                          final idx = keys.indexOf(k);
                          final hue = (time * 55 + idx * 17) % 360;
                          final col = HSVColor.fromAHSV(
                            1,
                            hue,
                            0.72,
                            1,
                          ).toColor();
                          return GestureDetector(
                            onTapDown: (d) {
                              final box =
                                  context.findRenderObject() as RenderBox?;
                              Offset pos = Offset(w / 2, h / 2);
                              if (box != null) {
                                pos = box.globalToLocal(
                                  d.globalPosition,
                                );
                              }
                              onTapKey(k, pos);
                            },
                            child: Container(
                              width: 34,
                              height: 38,
                              alignment: Alignment.center,
                              decoration: BoxDecoration(
                                color: fade(kPanel, 0.92),
                                borderRadius: BorderRadius.circular(8),
                                border: Border.all(
                                  color: fade(col, 0.85),
                                  width: 1.3,
                                ),
                                boxShadow: [
                                  BoxShadow(
                                    color: fade(col, 0.35),
                                    blurRadius: 6,
                                  ),
                                ],
                              ),
                              child: Text(
                                k,
                                style: TextStyle(
                                  color: Color.lerp(kWhite, col, 0.35)!,
                                  fontSize: 16,
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                            ),
                          );
                        }).toList(),
                      ),
                    ),
                  ),
                  const SizedBox(height: 4),
                  SizedBox(
                    height: 40,
                    child: Row(
                      children: [
                        _actionBtn(
                          english ? 'ع' : 'EN',
                          kCyan,
                          onToggleLang,
                        ),
                        const SizedBox(width: 4),
                        _actionBtn(
                          symbols ? 'أبج' : '#+=',
                          kGold,
                          onToggleSymbols,
                        ),
                        const SizedBox(width: 4),
                        Expanded(
                          child: GestureDetector(
                            onTapDown: (d) {
                              final box =
                                  context.findRenderObject() as RenderBox?;
                              Offset pos = Offset(w / 2, h - 20);
                              if (box != null) {
                                pos = box.globalToLocal(d.globalPosition);
                              }
                              onTapKey(' ', pos);
                            },
                            child: Container(
                              alignment: Alignment.center,
                              decoration: BoxDecoration(
                                color: fade(kPanel, 0.9),
                                borderRadius: BorderRadius.circular(8),
                                border: Border.all(color: fade(kGreen, 0.75)),
                              ),
                              child: Text(
                                'مسافة',
                                style: TextStyle(
                                  color: fade(kWhite, 0.9),
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                            ),
                          ),
                        ),
                        const SizedBox(width: 4),
                        _actionBtn(
                          '↵',
                          kPurple,
                          () => onTapKey('__ENTER__', Offset(w * 0.9, h - 20)),
                        ),
                        const SizedBox(width: 4),
                        _actionBtn(
                          '⌫',
                          kRed,
                          () => onTapKey('__BACK__', Offset(w * 0.95, h - 20)),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
          ],
        );
      },
    );
  }

  Widget _actionBtn(String label, Color col, VoidCallback onTap) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        width: 48,
        height: 40,
        alignment: Alignment.center,
        decoration: BoxDecoration(
          color: fade(col, 0.22),
          borderRadius: BorderRadius.circular(8),
          border: Border.all(color: fade(col, 0.8)),
        ),
        child: Text(
          label,
          style: TextStyle(
            color: Color.lerp(kWhite, col, 0.4)!,
            fontWeight: FontWeight.bold,
            fontSize: 13,
          ),
        ),
      ),
    );
  }
}

class _KbBgPainter extends CustomPainter {
  final double time;
  final List<_Burst> bursts;
  _KbBgPainter(this.time, this.bursts);

  @override
  void paint(Canvas canvas, Size size) {
    final rect = Offset.zero & size;
    final basePaint = Paint()
      ..shader = LinearGradient(
        begin: Alignment.topLeft,
        end: Alignment.bottomRight,
        colors: [
          const Color(0xFF04060E),
          const Color(0xFF080B16),
          const Color(0xFF020308),
        ],
      ).createShader(rect);
    canvas.drawRect(rect, basePaint);

    // توهجات خلفية خفيفة بتدور مع الوقت
    for (var i = 0; i < 3; i++) {
      final a = time * 0.45 + i * (pi * 2 / 3);
      final cx = size.width * (0.5 + 0.28 * cos(a));
      final cy = size.height * (0.5 + 0.25 * sin(a));
      final hue = (time * 50 + i * 120) % 360;
      final c = HSVColor.fromAHSV(1, hue, 0.75, 1).toColor();
      final p = Paint()
        ..shader = RadialGradient(
          colors: [fade(c, 0.16), fade(c, 0.0)],
        ).createShader(Rect.fromCircle(center: Offset(cx, cy), radius: size.width * 0.35));
      canvas.drawRect(rect, p);
    }

    // انفجارات الألوان عند الضغط
    for (final b in bursts) {
      final t = (b.age / b.maxAge).clamp(0.0, 1.0).toDouble();
      final alpha = (1.0 - t) * 0.85;
      final r = 8 + t * 55;
      final ring = Paint()
        ..style = PaintingStyle.stroke
        ..strokeWidth = 2.2 * (1 - t) + 0.4
        ..color = fade(b.color, alpha)
        ..maskFilter = const MaskFilter.blur(BlurStyle.normal, 5);
      canvas.drawCircle(b.pos, r, ring);

      for (var j = 0; j < 6; j++) {
        final ang = j * (pi * 2 / 6) + t * 2.5;
        final px = b.pos.dx + cos(ang) * r * 0.85;
        final py = b.pos.dy + sin(ang) * r * 0.85;
        final hue2 = (HSVColor.fromColor(b.color).hue + j * 45) % 360;
        final c2 = HSVColor.fromAHSV(1, hue2, 0.85, 1).toColor();
        canvas.drawCircle(
          Offset(px, py),
          2.2 * (1 - t) + 0.5,
          Paint()..color = fade(c2, alpha),
        );
      }
    }
  }

  @override
  bool shouldRepaint(covariant _KbBgPainter old) => true;
}
<<<END>>>

<<<FILE:screens/image_screen.dart>>>
import 'dart:io';
import 'dart:math';
import 'dart:typed_data';
import 'package:flutter/material.dart';
import 'package:image/image.dart' as img;
import 'package:open_filex/open_filex.dart';
import 'package:path/path.dart' as p;
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class ImageScreen extends StatefulWidget {
  final Note note;
  const ImageScreen({super.key, required this.note});
  @override
  State<ImageScreen> createState() => _ImageScreenState();
}

class _ImageScreenState extends State<ImageScreen>
    with SingleTickerProviderStateMixin {
  late Note note;
  File? _file;
  Uint8List? _origBytes;
  img.Image? _working;
  int _origW = 0, _origH = 0;
  bool _loading = true;
  bool _saving = false;

  double _zoom = 1.0;
  double _brightness = 1.0;
  double _trimLeft = 0.0;
  double _trimRight = 0.0;
  double _trimTop = 0.0;
  double _trimBottom = 0.0;
  bool _grayscale = false;
  String _shape = 'original'; // original | square | circle | 16:9 | 9:16
  bool _animate = false;
  bool _playingMotion = false;
  int _filterVersion = 0;

  late final AnimationController _motionCtrl;
  Timer? _motionTimer;
  int _frameIndex = 0;
  Uint8List? _motionFrameBytes;
  final List<Uint8List> _frames = [];

  @override
  void initState() {
    super.initState();
    note = widget.note;
    _motionCtrl = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 6),
    )..repeat();
    _load();
  }

  Future<void> _load() async {
    final abs = await resolvePath(note.path);
    final f = File(abs);
    if (!await f.exists()) {
      if (mounted) setState(() => _loading = false);
      return;
    }
    final bytes = await f.readAsBytes();
    final decoded = img.decodeImage(bytes);
    if (!mounted) return;
    setState(() {
      _file = f;
      _origBytes = bytes;
      _origW = decoded?.width ?? 0;
      _origH = decoded?.height ?? 0;
      _working = decoded;
      _loading = false;
    });
  }

  void _resetEdits() {
    final decoded = _origBytes == null ? null : img.decodeImage(_origBytes!);
    setState(() {
      _working = decoded;
      _brightness = 1.0;
      _trimLeft = 0;
      _trimRight = 0;
      _trimTop = 0;
      _trimBottom = 0;
      _grayscale = false;
      _shape = 'original';
      _animate = false;
      _playingMotion = false;
      _motionFrameBytes = null;
      _filterVersion++;
    });
  }

  img.Image? _applyFilters(img.Image src) {
    var out = src;
    if (_trimLeft > 0 ||
        _trimRight > 0 ||
        _trimTop > 0 ||
        _trimBottom > 0) {
      final x1 = (_trimLeft / 100 * out.width).round().clamp(0, out.width - 1);
      final x2 =
          ((1 - _trimRight / 100) * out.width).round().clamp(x1 + 1, out.width);
      final y1 = (_trimTop / 100 * out.height).round().clamp(0, out.height - 1);
      final y2 =
          ((1 - _trimBottom / 100) * out.height).round().clamp(y1 + 1, out.height);
      out = img.copyCrop(
        out,
        x: x1,
        y: y1,
        width: x2 - x1,
        height: y2 - y1,
      );
    }
    if (_brightness != 1.0) {
      out = img.adjustColor(out, brightness: _brightness);
    }
    if (_grayscale) {
      out = img.grayscale(out);
    }
    if (_shape == 'square') {
      final side = min(out.width, out.height);
      final x = (out.width - side) ~/ 2;
      final y = (out.height - side) ~/ 2;
      out = img.copyCrop(out, x: x, y: y, width: side, height: side);
    } else if (_shape == '16:9') {
      final w = out.width;
      final h = max(1, (w * 9 / 16).round());
      if (h <= out.height) {
        final y = (out.height - h) ~/ 2;
        out = img.copyCrop(out, x: 0, y: y, width: w, height: h);
      }
    } else if (_shape == '9:16') {
      final h = out.height;
      final w = max(1, (h * 9 / 16).round());
      if (w <= out.width) {
        final x = (out.width - w) ~/ 2;
        out = img.copyCrop(out, x: x, y: 0, width: w, height: h);
      }
    } else if (_shape == 'circle') {
      final side = min(out.width, out.height);
      final x = (out.width - side) ~/ 2;
      final y = (out.height - side) ~/ 2;
      final cropped = img.copyCrop(out, x: x, y: y, width: side, height: side);
      final r = side / 2;
      for (var py = 0; py < side; py++) {
        for (var px = 0; px < side; px++) {
          final dx = px - r;
          final dy = py - r;
          if (dx * dx + dy * dy > r * r) {
            cropped.setPixelRgba(px, py, 0, 0, 0, 0);
          }
        }
      }
      out = cropped;
    }
    return out;
  }

  Future<void> _applyRotate(int angle) async {
    if (_working == null) return;
    setState(() {
      _working = img.copyRotate(_working!, angle: angle);
      _filterVersion++;
    });
  }

  void _flipH() {
    if (_working == null) return;
    setState(() {
      _working = img.flipHorizontal(_working!);
      _filterVersion++;
    });
  }

  void _flipV() {
    if (_working == null) return;
    setState(() {
      _working = img.flipVertical(_working!);
      _filterVersion++;
    });
  }

  Future<void> _autoTrim() async {
    if (_working == null) return;
    // إزالة الزوائد بناءً على مسح الحواف المتشابهة
    var src = _working!;
    final ref = src.getPixel(0, 0);
    int left = 0, right = src.width - 1, top = 0, bottom = src.height - 1;
    bool same(int x, int y) {
      final c = src.getPixel(x, y);
      return (c.r - ref.r).abs() < 18 &&
          (c.g - ref.g).abs() < 18 &&
          (c.b - ref.b).abs() < 18;
    }

    while (left < right) {
      var all = true;
      for (var y = top; y <= bottom; y += max(1, src.height ~/ 40)) {
        if (!same(left, y)) {
          all = false;
          break;
        }
      }
      if (!all) break;
      left++;
    }
    while (right > left) {
      var all = true;
      for (var y = top; y <= bottom; y += max(1, src.height ~/ 40)) {
        if (!same(right, y)) {
          all = false;
          break;
        }
      }
      if (!all) break;
      right--;
    }
    while (top < bottom) {
      var all = true;
      for (var x = left; x <= right; x += max(1, src.width ~/ 40)) {
        if (!same(x, top)) {
          all = false;
          break;
        }
      }
      if (!all) break;
      top++;
    }
    while (bottom > top) {
      var all = true;
      for (var x = left; x <= right; x += max(1, src.width ~/ 40)) {
        if (!same(x, bottom)) {
          all = false;
          break;
        }
      }
      if (!all) break;
      bottom--;
    }
    if (right - left > 10 && bottom - top > 10) {
      src = img.copyCrop(
        src,
        x: left,
        y: top,
        width: right - left + 1,
        height: bottom - top + 1,
      );
      setState(() {
        _working = src;
        _filterVersion++;
      });
    }
  }

  Future<void> _buildMotionFrames() async {
    if (_working == null) return;
    final base = _applyFilters(_working!);
    final frames = <Uint8List>[];
    for (var i = 0; i < 12; i++) {
      final scale = 1.0 + 0.08 * sin(i * pi / 6);
      final w = max(1, (base.width * scale).round());
      final resized = img.copyResize(base, width: w);
      final x = max(0, (resized.width - base.width) ~/ 2);
      final y = max(0, (resized.height - base.height) ~/ 2);
      final cropped = img.copyCrop(
        resized,
        x: min(x, max(0, resized.width - base.width)),
        y: min(y, max(0, resized.height - base.height)),
        width: min(base.width, resized.width),
        height: min(base.height, resized.height),
      );
      frames.add(Uint8List.fromList(img.encodeJpg(cropped, quality: 82)));
    }
    if (!mounted) return;
    setState(() {
      _frames
        ..clear()
        ..addAll(frames);
      _playingMotion = true;
      _frameIndex = 0;
      _motionFrameBytes = frames.first;
    });
    _motionTimer?.cancel();
    _motionTimer = Timer.periodic(const Duration(milliseconds: 220), (_) {
      if (!mounted || _frames.isEmpty) return;
      setState(() {
        _frameIndex = (_frameIndex + 1) % _frames.length;
        _motionFrameBytes = _frames[_frameIndex];
      });
    });
  }

  Future<void> _saveChanges() async {
    if (_working == null || _file == null || _saving) return;
    setState(() => _saving = true);
    try {
      var result = _applyFilters(_working!);
      final abs = _file!.path;
      final ext = p.extension(abs).toLowerCase();
      final bytes = (ext == '.png')
          ? img.encodePng(result)
          : img.encodeJpg(result, quality: 92);
      await _file!.writeAsBytes(bytes, flush: true);

      // توليد thumbnail مصغرة
      final thumb = img.copyResize(result, width: min(240, result.width));
      await File('${abs}_thumb.jpg')
          .writeAsBytes(img.encodeJpg(thumb, quality: 75), flush: true);

      final all = await loadAll();
      final i = all.indexWhere((n) => n.id == note.id);
      if (i >= 0) {
        all[i] = note.cp();
        await saveAll(all);
      }
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('تم حفظ التعديلات')),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('خطأ في الحفظ: $e')),
        );
      }
    } finally {
      if (mounted) setState(() => _saving = false);
    }
  }

  @override
  void dispose() {
    _motionTimer?.cancel();
    _motionCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final currentW = _working?.width ?? _origW;
    final currentH = _working?.height ?? _origH;

    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: Text(
          note.title.isEmpty ? 'محرر الصور' : note.title,
          style: const TextStyle(color: kWhite),
        ),
        actions: [
          IconButton(
            onPressed: () async {
              if (_file != null && _file!.existsSync()) {
                await OpenFilex.open(_file!.path);
              }
            },
            icon: const Icon(Icons.open_in_new, color: kCyan),
          ),
          IconButton(
            onPressed: _resetEdits,
            icon: const Icon(Icons.restore, color: kGold),
            tooltip: 'إعادة تعيين',
          ),
        ],
      ),
      body: SpaceBg(
        child: _loading
            ? const Center(child: CircularProgressIndicator(color: kCyan))
            : _working == null
                ? const Center(
                    child: Icon(Icons.broken_image,
                        color: Colors.white54, size: 72),
                  )
                : Column(
                    children: [
                      Padding(
                        padding: const EdgeInsets.symmetric(
                          horizontal: 14,
                          vertical: 8,
                        ),
                        child: Row(
                          children: [
                            _badge('${currentW} × ${currentH} px', kCyan),
                            const SizedBox(width: 8),
                            _badge(
                              '${(note.size ?? 0) ~/ 1024} KB',
                              kGold,
                            ),
                            const Spacer(),
                            _badge(
                              _playingMotion ? 'متحركة ✨' : 'ثابتة',
                              _playingMotion ? kPurple : kGreen,
                            ),
                          ],
                        ),
                      ),
                      Expanded(
                        child: Center(
                          child: InteractiveViewer(
                            minScale: 0.6,
                            maxScale: 5.0,
                            child: _playingMotion && _motionFrameBytes != null
                                ? Image.memory(
                                    _motionFrameBytes!,
                                    fit: BoxFit.contain,
                                  )
                                : _buildPreview(),
                          ),
                        ),
                      ),
                      Container(
                        decoration: BoxDecoration(
                          color: fade(kPanel, 0.9),
                          borderRadius: const BorderRadius.vertical(
                            top: Radius.circular(20),
                          ),
                          border: Border(
                            top: BorderSide(color: fade(kCyan, 0.4)),
                          ),
                        ),
                        padding: const EdgeInsets.fromLTRB(14, 10, 14, 14),
                        child: Column(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            SizedBox(
                              height: 36,
                              child: ListView(
                                scrollDirection: Axis.horizontal,
                                children: [
                                  _tool('تدوير 90°', Icons.rotate_right, kCyan,
                                      () => _applyRotate(90)),
                                  _tool('تدوير -90°', Icons.rotate_left, kCyan,
                                      () => _applyRotate(-90)),
                                  _tool('قلب أفقي', Icons.flip, kPurple,
                                      _flipH),
                                  _tool('قلب رأسي', Icons.flip_camera_android,
                                      kPurple, _flipV),
                                  _tool('إزالة الزوائد', Icons.crop_free,
                                      kGold, _autoTrim),
                                  _tool(
                                    _shape == 'square' ? 'مربع ✓' : 'مربع',
                                    Icons.crop_square,
                                    kGreen,
                                    () => setState(() {
                                      _shape =
                                          _shape == 'square' ? 'original' : 'square';
                                      _filterVersion++;
                                    }),
                                  ),
                                  _tool(
                                    _shape == 'circle' ? 'دائرة ✓' : 'دائرة',
                                    Icons.circle_outlined,
                                    kGreen,
                                    () => setState(() {
                                      _shape =
                                          _shape == 'circle' ? 'original' : 'circle';
                                      _filterVersion++;
                                    }),
                                  ),
                                  _tool(
                                    _shape == '16:9' ? '16:9 ✓' : '16:9',
                                    Icons.aspect_ratio,
                                    kOrange,
                                    () => setState(() {
                                      _shape =
                                          _shape == '16:9' ? 'original' : '16:9';
                                      _filterVersion++;
                                    }),
                                  ),
                                  _tool(
                                    _grayscale ? 'رمادي ✓' : 'رمادي',
                                    Icons.filter_b_and_w,
                                    kWhite,
                                    () => setState(() {
                                      _grayscale = !_grayscale;
                                      _filterVersion++;
                                    }),
                                  ),
                                  _tool(
                                    _playingMotion
                                        ? 'إيقاف الحركة'
                                        : 'تحريك الصورة',
                                    Icons.animation,
                                    kPurple,
                                    () {
                                      if (_playingMotion) {
                                        _motionTimer?.cancel();
                                        setState(() => _playingMotion = false);
                                      } else {
                                        _buildMotionFrames();
                                      }
                                    },
                                  ),
                                ],
                              ),
                            ),
                            const SizedBox(height: 10),
                            Row(
                              children: [
                                const Text('سطع',
                                    style: TextStyle(
                                        color: kWhite, fontSize: 12)),
                                Expanded(
                                  child: Slider(
                                    value: _brightness.clamp(0.4, 1.8),
                                    min: 0.4,
                                    max: 1.8,
                                    activeColor: kGold,
                                    onChanged: (v) => setState(() {
                                      _brightness = v;
                                      _filterVersion++;
                                    }),
                                  ),
                                ),
                              ],
                            ),
                            Row(
                              children: [
                                const Text('قص يسار',
                                    style: TextStyle(
                                        color: kWhite, fontSize: 11)),
                                Expanded(
                                  child: Slider(
                                    value: _trimLeft.clamp(0.0, 45.0),
                                    max: 45,
                                    activeColor: kCyan,
                                    onChanged: (v) => setState(() {
                                      _trimLeft = v;
                                      _filterVersion++;
                                    }),
                                  ),
                                ),
                                const Text('يمين',
                                    style: TextStyle(
                                        color: kWhite, fontSize: 11)),
                                Expanded(
                                  child: Slider(
                                    value: _trimRight.clamp(0.0, 45.0),
                                    max: 45,
                                    activeColor: kCyan,
                                    onChanged: (v) => setState(() {
                                      _trimRight = v;
                                      _filterVersion++;
                                    }),
                                  ),
                                ),
                              ],
                            ),
                            Row(
                              children: [
                                const Text('قص أعلى',
                                    style: TextStyle(
                                        color: kWhite, fontSize: 11)),
                                Expanded(
                                  child: Slider(
                                    value: _trimTop.clamp(0.0, 45.0),
                                    max: 45,
                                    activeColor: kPurple,
                                    onChanged: (v) => setState(() {
                                      _trimTop = v;
                                      _filterVersion++;
                                    }),
                                  ),
                                ),
                                const Text('أسفل',
                                    style: TextStyle(
                                        color: kWhite, fontSize: 11)),
                                Expanded(
                                  child: Slider(
                                    value: _trimBottom.clamp(0.0, 45.0),
                                    max: 45,
                                    activeColor: kPurple,
                                    onChanged: (v) => setState(() {
                                      _trimBottom = v;
                                      _filterVersion++;
                                    }),
                                  ),
                                ),
                              ],
                            ),
                            const SizedBox(height: 6),
                            SizedBox(
                              width: double.infinity,
                              height: 46,
                              child: NeonBtn(
                                color: kGreen,
                                pulse: _saving,
                                onTap: _saveChanges,
                                child: Text(_saving ? 'جارٍ الحفظ...' : 'حفظ الصورة'),
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
      ),
    );
  }

  Widget _buildPreview() {
    final edited = _applyFilters(_working!);
    final bytes = img.encodeJpg(edited, quality: 80);
    return Image.memory(
      Uint8List.fromList(bytes),
      key: ValueKey(_filterVersion),
      fit: BoxFit.contain,
    );
  }

  Widget _badge(String text, Color color) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 5),
      decoration: BoxDecoration(
        color: fade(color, 0.16),
        borderRadius: BorderRadius.circular(10),
        border: Border.all(color: fade(color, 0.6)),
      ),
      child: Text(
        text,
        style: TextStyle(
          color: Color.lerp(kWhite, color, 0.4),
          fontSize: 11,
          fontWeight: FontWeight.bold,
        ),
      ),
    );
  }

  Widget _tool(String label, IconData icon, Color color, VoidCallback onTap) {
    return Padding(
      padding: const EdgeInsets.only(left: 8),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(10),
        child: Container(
          padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 6),
          decoration: BoxDecoration(
            color: fade(kPanel, 0.9),
            borderRadius: BorderRadius.circular(10),
            border: Border.all(color: fade(color, 0.65)),
          ),
          child: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(icon, size: 16, color: color),
              const SizedBox(width: 5),
              Text(
                label,
                style: const TextStyle(
                  color: kWhite,
                  fontSize: 12,
                  fontWeight: FontWeight.w600,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
<<<END>>>
<<<FILE:tts_helper.dart>>>
import 'package:flutter_tts/flutter_tts.dart';

class TtsHelper {
  static final FlutterTts _tts = FlutterTts();
  static bool _initialized = false;

  static Future<void> _init() async {
    if (_initialized) return;
    _initialized = true;
    try {
      await _tts.awaitSpeakCompletion(true);
      await _tts.setSpeechRate(0.5);
      await _tts.setVolume(1.0);
      await _tts.setPitch(1.0);
      await _tts.setLanguage('ar-EG');
    } catch (_) {}
  }

  static Future<void> speak(
    String text, {
    String? lang,
    double rate = 0.5,
    double pitch = 1.0,
  }) async {
    await _init();
    final clean = text.trim();
    if (clean.isEmpty) return;
    try {
      await _tts.stop();
      if (lang != null) {
        await _tts.setLanguage(lang);
      } else {
        // اختيار تلقائي للغة حسب وجود حروف عربية
        final hasArabic = RegExp(r'[\u0600-\u06FF]').hasMatch(clean);
        await _tts.setLanguage(hasArabic ? 'ar-EG' : 'en-US');
      }
      await _tts.setSpeechRate(rate.clamp(0.2, 1.0));
      await _tts.setPitch(pitch.clamp(0.5, 2.0));
      await _tts.speak(clean);
    } catch (_) {}
  }

  static Future<void> stop() async {
    try {
      await _tts.stop();
    } catch (_) {}
  }

  static Future<List<String>> getLanguages() async {
    await _init();
    try {
      final raw = await _tts.getLanguages;
      if (raw is List) {
        return raw.map((e) => '$e').toList();
      }
    } catch (_) {}
    return const ['ar-EG', 'ar-SA', 'en-US', 'en-GB'];
  }
}
<<<END>>>

<<<FILE:screens/audio_screen.dart>>>
import 'dart:io';
import 'dart:math';
import 'package:audioplayers/audioplayers.dart';
import 'package:flutter/material.dart';
import 'package:open_filex/open_filex.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class AudioScreen extends StatefulWidget {
  final Note note;
  const AudioScreen({super.key, required this.note});
  @override
  State<AudioScreen> createState() => _AudioScreenState();
}

class _AudioScreenState extends State<AudioScreen>
    with SingleTickerProviderStateMixin {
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
    eq = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 900),
    );
    player.onPositionChanged.listen((d) {
      if (mounted) setState(() => pos = d);
    });
    player.onDurationChanged.listen((d) {
      if (mounted) setState(() => dur = d);
    });
    player.onPlayerComplete.listen((_) {
      if (mounted) {
        setState(() {
          playing = false;
          pos = Duration.zero;
          _hasStarted = false;
        });
      }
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
      if (mounted) {
        setState(() {
          playing = true;
          error = null;
        });
      }
      eq.repeat();
    } catch (e) {
      if (mounted) {
        setState(() {
          error = 'تعذر التشغيل: $e';
          playing = false;
        });
      }
      eq.stop();
    }
  }

  Future<void> _addToProject() async {
    final projects = await loadProjects();
    if (!mounted) return;
    final chosen = await showModalBottomSheet<String?>(
      context: context,
      backgroundColor: kPanel,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(22)),
      ),
      builder: (sheet) => SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'دمج الصوت داخل مشروع',
                style: TextStyle(
                  color: kWhite,
                  fontSize: 18,
                  fontWeight: FontWeight.bold,
                ),
              ),
              const SizedBox(height: 10),
              if (projects.isEmpty)
                const Padding(
                  padding: EdgeInsets.all(12),
                  child: Text(
                    'لا توجد مشاريع بعد، أنشئ مشروعًا أولًا من زر المشاريع',
                    style: TextStyle(color: Colors.white60),
                  ),
                )
              else
                ...projects.map(
                  (pr) => ListTile(
                    leading: Icon(Icons.folder, color: hexColor(pr.color)),
                    title: Text(pr.name, style: const TextStyle(color: kWhite)),
                    onTap: () => Navigator.pop(sheet, pr.id),
                  ),
                ),
            ],
          ),
        ),
      ),
    );
    if (chosen == null) return;
    final all = await loadAll();
    final i = all.indexWhere((n) => n.id == note.id);
    if (i >= 0) {
      all[i] = note.cp(pid: chosen);
      await saveAll(all);
      if (mounted) {
        setState(() => note = all[i]);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('تمت إضافة الصوت للمشروع')),
        );
      }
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
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: Text(
          note.title.isEmpty ? 'مشغل الصوت' : note.title,
          style: const TextStyle(color: kWhite),
        ),
        actions: [
          IconButton(
            onPressed: () async {
              final abs = await resolvePath(note.path);
              if (File(abs).existsSync()) await OpenFilex.open(abs);
            },
            icon: const Icon(Icons.open_in_new, color: kCyan),
          ),
          IconButton(
            onPressed: _addToProject,
            icon: const Icon(Icons.playlist_add, color: kGold),
            tooltip: 'دمج في مشروع',
          ),
        ],
      ),
      body: SpaceBg(
        child: SafeArea(
          child: Padding(
            padding: const EdgeInsets.all(22),
            child: Column(
              children: [
                const Spacer(),
                Container(
                  width: 110,
                  height: 110,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    color: fade(kPurple, 0.15),
                    border: Border.all(color: fade(kPurple, 0.6), width: 1.5),
                    boxShadow: [
                      BoxShadow(color: fade(kPurple, 0.35), blurRadius: 24),
                    ],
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
                        children: List.generate(14, (i) {
                          final amp = playing
                              ? (0.25 + ((sin(t + i * 0.7) + 1) / 2) * 0.75)
                              : 0.15;
                          final color = HSVColor.fromAHSV(
                            1,
                            ((i * 28 + eq.value * 200) % 360),
                            0.75,
                            1,
                          ).toColor();
                          return Container(
                            width: 5,
                            height: 12 + amp * 34,
                            margin: const EdgeInsets.symmetric(horizontal: 2.5),
                            decoration: BoxDecoration(
                              borderRadius: BorderRadius.circular(4),
                              color: color,
                              boxShadow: [
                                BoxShadow(color: fade(color, 0.5), blurRadius: 6),
                              ],
                            ),
                          );
                        }),
                      ),
                    );
                  },
                ),
                const SizedBox(height: 14),
                Text(
                  note.orig ?? note.title,
                  textAlign: TextAlign.center,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(
                    color: kWhite,
                    fontSize: 16,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                if (error != null) ...[
                  const SizedBox(height: 8),
                  Text(error!, style: const TextStyle(color: kRed)),
                ],
                const SizedBox(height: 14),
                Slider(
                  value: val,
                  max: safeMax,
                  activeColor: kPurple,
                  inactiveColor: Colors.white24,
                  onChanged: (v) => player.seek(Duration(milliseconds: v.toInt())),
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Text(
                      fmt(pos),
                      style: TextStyle(color: fade(kWhite, 0.7), fontSize: 12),
                    ),
                    Text(
                      fmt(dur),
                      style: TextStyle(color: fade(kWhite, 0.7), fontSize: 12),
                    ),
                  ],
                ),
                const SizedBox(height: 20),
                SizedBox(
                  width: 84,
                  height: 84,
                  child: NeonBtn(
                    color: kPurple,
                    pulse: playing,
                    onTap: _toggle,
                    child: Icon(
                      playing ? Icons.pause : Icons.play_arrow,
                      size: 42,
                      color: kWhite,
                    ),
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
<<<END>>>

<<<FILE:screens/video_screen.dart>>>
import 'dart:convert';
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:video_player/video_player.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class _OverlayPart {
  String text;
  double startSec;
  double durationSec;
  String position; // top | center | bottom
  _OverlayPart({
    required this.text,
    this.startSec = 0,
    this.durationSec = 4,
    this.position = 'bottom',
  });

  Map<String, dynamic> toJ() => {
        'text': text,
        'start': startSec,
        'dur': durationSec,
        'pos': position,
      };

  factory _OverlayPart.fromJ(Map<String, dynamic> j) => _OverlayPart(
        text: '${j['text'] ?? ''}',
        startSec: (j['start'] as num?)?.toDouble() ?? 0,
        durationSec: (j['dur'] as num?)?.toDouble() ?? 4,
        position: '${j['pos'] ?? 'bottom'}',
      );
}

class VideoScreen extends StatefulWidget {
  final Note note;
  const VideoScreen({super.key, required this.note});
  @override
  State<VideoScreen> createState() => _VideoScreenState();
}

class _VideoScreenState extends State<VideoScreen> {
  late Note note;
  VideoPlayerController? _ctrl;
  bool _loading = true;
  bool _init = false;
  String? _err;

  double _trimStart = 0.0;
  double _trimEnd = 100.0;
  double _speed = 1.0;

  final List<_OverlayPart> _parts = [];
  Note? _attachedAudio;
  List<Note> _allNotes = [];

  @override
  void initState() {
    super.initState();
    note = widget.note;
    _loadMeta();
    _initVideo();
  }

  void _loadMeta() {
    try {
      if (note.body.trim().startsWith('{')) {
        final j = jsonDecode(note.body) as Map<String, dynamic>;
        _trimStart = (j['trimStart'] as num?)?.toDouble() ?? 0.0;
        _trimEnd = (j['trimEnd'] as num?)?.toDouble() ?? 100.0;
        _speed = (j['speed'] as num?)?.toDouble() ?? 1.0;
        final list = j['parts'];
        if (list is List) {
          _parts.clear();
          for (final e in list) {
            if (e is Map) {
              _parts.add(_OverlayPart.fromJ(Map<String, dynamic>.from(e)));
            }
          }
        }
        final audioId = j['audioId'] as String?;
        if (audioId != null) {
          loadAll().then((all) {
            _allNotes = all;
            final found = all.where((n) => n.id == audioId).toList();
            if (found.isNotEmpty && mounted) {
              setState(() => _attachedAudio = found.first);
            }
          });
        } else {
          loadAll().then((all) {
            if (mounted) setState(() => _allNotes = all);
          });
        }
      } else {
        loadAll().then((all) {
          if (mounted) setState(() => _allNotes = all);
        });
      }
    } catch (_) {}
  }

  Future<void> _initVideo() async {
    try {
      final abs = await resolvePath(note.path);
      final f = File(abs);
      if (!await f.exists()) {
        if (mounted) {
          setState(() {
            _loading = false;
            _err = 'ملف الفيديو غير موجود';
          });
        }
        return;
      }
      final c = VideoPlayerController.file(f);
      _ctrl = c;
      await c.initialize();
      await c.setLooping(false);
      if (mounted) {
        setState(() {
          _init = true;
          _loading = false;
        });
      }
    } catch (e) {
      if (mounted) {
        setState(() {
          _loading = false;
          _err = 'تعذر تشغيل الفيديو: $e';
        });
      }
    }
  }

  Future<void> _saveMeta() async {
    final payload = jsonEncode({
      'trimStart': _trimStart,
      'trimEnd': _trimEnd,
      'speed': _speed,
      'parts': _parts.map((p) => p.toJ()).toList(),
      'audioId': _attachedAudio?.id,
    });
    final upd = note.cp(b: payload);
    final all = await loadAll();
    final i = all.indexWhere((n) => n.id == note.id);
    if (i >= 0) {
      all[i] = upd;
    } else {
      all.insert(0, upd);
    }
    await saveAll(all);
    if (mounted) {
      setState(() => note = upd);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('تم حفظ تعديلات الفيديو والمشهد')),
      );
    }
  }

  Future<void> _addTextPart() async {
    final txtCtrl = TextEditingController();
    final durCtrl = TextEditingController(text: '4');
    final startCtrl = TextEditingController(text: '0');
    String pos = 'bottom';

    final ok = await showDialog<bool>(
      context: context,
      builder: (c) => StatefulBuilder(
        builder: (ctx, setS) => AlertDialog(
          backgroundColor: kPanel,
          title: const Text(
            'إضافة نص/جملة على الفيديو',
            style: TextStyle(color: kWhite, fontSize: 16),
          ),
          content: SingleChildScrollView(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                TextField(
                  controller: txtCtrl,
                  style: const TextStyle(color: kWhite),
                  decoration: const InputDecoration(
                    hintText: 'اكتب النص هنا...',
                    hintStyle: TextStyle(color: Colors.white54),
                  ),
                ),
                const SizedBox(height: 8),
                Row(
                  children: [
                    Expanded(
                      child: TextField(
                        controller: startCtrl,
                        keyboardType: TextInputType.number,
                        style: const TextStyle(color: kWhite),
                        decoration: const InputDecoration(
                          labelText: 'بداية (ث)',
                          labelStyle: TextStyle(color: Colors.white60),
                        ),
                      ),
                    ),
                    const SizedBox(width: 8),
                    Expanded(
                      child: TextField(
                        controller: durCtrl,
                        keyboardType: TextInputType.number,
                        style: const TextStyle(color: kWhite),
                        decoration: const InputDecoration(
                          labelText: 'المدة (ث)',
                          labelStyle: TextStyle(color: Colors.white60),
                        ),
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 10),
                Wrap(
                  spacing: 6,
                  children: ['top', 'center', 'bottom'].map((p) {
                    final selected = pos == p;
                    final label = p == 'top'
                        ? 'أعلى'
                        : p == 'center'
                            ? 'وسط'
                            : 'أسفل';
                    return ChoiceChip(
                      selected: selected,
                      label: Text(label),
                      selectedColor: fade(kCyan, 0.35),
                      backgroundColor: fade(kBg, 0.5),
                      onSelected: (_) => setS(() => pos = p),
                    );
                  }).toList(),
                ),
              ],
            ),
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(c, false),
              child: const Text('إلغاء', style: TextStyle(color: kCyan)),
            ),
            TextButton(
              onPressed: () => Navigator.pop(c, true),
              child: const Text('إضافة', style: TextStyle(color: kGreen)),
            ),
          ],
        ),
      ),
    );

    if (ok != true) return;
    final rawText = txtCtrl.text.trim();
    if (rawText.isEmpty) return;
    final start = double.tryParse(startCtrl.text.trim()) ?? 0;
    final dur = double.tryParse(durCtrl.text.trim()) ?? 4;

    // تقسيم النص تلقائيًا إلى جمل/أجزاء عند النقاط أو الأسطر
    final segments = rawText
        .split(RegExp(r'[\.\!\?؟\n]+'))
        .map((s) => s.trim())
        .where((s) => s.isNotEmpty)
        .toList();

    if (segments.isEmpty) return;
    double cursor = start;
    for (final seg in segments) {
      _parts.add(
        _OverlayPart(
          text: seg,
          startSec: cursor,
          durationSec: dur,
          position: pos,
        ),
      );
      cursor += dur;
    }
    setState(() {});
    await _saveMeta();
  }

  Future<void> _pickAudioFromNotes() async {
    final audios = _allNotes.where((n) => n.type == 'audio').toList();
    if (audios.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('لا توجد تسجيلات صوتية محفوظة بعد')),
      );
      return;
    }
    final picked = await showModalBottomSheet<Note>(
      context: context,
      backgroundColor: kPanel,
      builder: (sheet) => SafeArea(
        child: ListView(
          shrinkWrap: true,
          padding: const EdgeInsets.all(12),
          children: [
            const Text(
              'اختر صوتًا لدمجه في الفيديو',
              textAlign: TextAlign.center,
              style: TextStyle(
                color: kWhite,
                fontSize: 16,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 8),
            ...audios.map(
              (a) => ListTile(
                leading: const Icon(Icons.headphones, color: kPurple),
                title: Text(
                  a.title.isEmpty ? 'تسجيل صوتي' : a.title,
                  style: const TextStyle(color: kWhite),
                ),
                onTap: () => Navigator.pop(sheet, a),
              ),
            ),
          ],
        ),
      ),
    );
    if (picked != null && mounted) {
      setState(() => _attachedAudio = picked);
      await _saveMeta();
    }
  }

  @override
  void dispose() {
    _ctrl?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final totalSec = _init && _ctrl != null
        ? _ctrl!.value.duration.inMilliseconds / 1000.0
        : 0.0;

    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: Text(
          note.title.isEmpty ? 'محرر الفيديو' : note.title,
          style: const TextStyle(color: kWhite),
        ),
        actions: [
          IconButton(
            onPressed: _saveMeta,
            icon: const Icon(Icons.save_outlined, color: kGreen),
          ),
        ],
      ),
      body: SpaceBg(
        child: _loading
            ? const Center(child: CircularProgressIndicator(color: kOrange))
            : _err != null
                ? Center(
                    child: Text(_err!, style: const TextStyle(color: kRed)),
                  )
                : Column(
                    children: [
                      Expanded(
                        child: Center(
                          child: _init && _ctrl != null
                              ? AspectRatio(
                                  aspectRatio: _ctrl!.value.aspectRatio == 0
                                      ? 16 / 9
                                      : _ctrl!.value.aspectRatio,
                                  child: Stack(
                                    alignment: Alignment.center,
                                    children: [
                                      VideoPlayer(_ctrl!),
                                      _buildOverlayPreview(totalSec),
                                      Positioned(
                                        bottom: 8,
                                        left: 8,
                                        right: 8,
                                        child: Row(
                                          children: [
                                            IconButton(
                                              onPressed: () {
                                                if (_ctrl!.value.isPlaying) {
                                                  _ctrl!.pause();
                                                } else {
                                                  _ctrl!.play();
                                                }
                                                setState(() {});
                                              },
                                              icon: Icon(
                                                _ctrl!.value.isPlaying
                                                    ? Icons.pause_circle_filled
                                                    : Icons.play_circle_fill,
                                                color: kWhite,
                                                size: 42,
                                              ),
                                            ),
                                            Expanded(
                                              child: VideoProgressIndicator(
                                                _ctrl!,
                                                allowScrubbing: true,
                                                colors: const VideoProgressColors(
                                                  playedColor: kOrange,
                                                  bufferedColor: Colors.white38,
                                                  backgroundColor: Colors.white12,
                                                ),
                                              ),
                                            ),
                                          ],
                                        ),
                                      ),
                                    ],
                                  ),
                                )
                              : const Icon(
                                  Icons.movie_outlined,
                                  color: Colors.white38,
                                  size: 72,
                                ),
                        ),
                      ),
                      Container(
                        decoration: BoxDecoration(
                          color: fade(kPanel, 0.92),
                          borderRadius: const BorderRadius.vertical(
                            top: Radius.circular(20),
                          ),
                          border: Border(
                            top: BorderSide(color: fade(kOrange, 0.45)),
                          ),
                        ),
                        padding: const EdgeInsets.all(12),
                        child: Column(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            Row(
                              children: [
                                Text(
                                  'السرعة: ${_speed.toStringAsFixed(2)}x',
                                  style: const TextStyle(
                                    color: kWhite,
                                    fontSize: 12,
                                  ),
                                ),
                                Expanded(
                                  child: Slider(
                                    value: _speed.clamp(0.25, 2.0),
                                    min: 0.25,
                                    max: 2.0,
                                    activeColor: kOrange,
                                    onChanged: (v) {
                                      setState(() => _speed = v);
                                      _ctrl?.setPlaybackSpeed(v);
                                    },
                                  ),
                                ),
                              ],
                            ),
                            Row(
                              children: [
                                const Text(
                                  'قص البداية %',
                                  style: TextStyle(
                                    color: kWhite,
                                    fontSize: 11,
                                  ),
                                ),
                                Expanded(
                                  child: Slider(
                                    value: _trimStart.clamp(0.0, 80.0),
                                    max: 80,
                                    activeColor: kCyan,
                                    onChanged: (v) =>
                                        setState(() => _trimStart = v),
                                  ),
                                ),
                                const Text(
                                  'النهاية %',
                                  style: TextStyle(
                                    color: kWhite,
                                    fontSize: 11,
                                  ),
                                ),
                                Expanded(
                                  child: Slider(
                                    value: _trimEnd.clamp(20.0, 100.0),
                                    min: 20,
                                    max: 100,
                                    activeColor: kCyan,
                                    onChanged: (v) =>
                                        setState(() => _trimEnd = v),
                                  ),
                                ),
                              ],
                            ),
                            const SizedBox(height: 6),
                            Row(
                              children: [
                                Expanded(
                                  child: SizedBox(
                                    height: 42,
                                    child: NeonBtn(
                                      color: kCyan,
                                      onTap: _addTextPart,
                                      child: const Text('إضافة نص/ترتيب'),
                                    ),
                                  ),
                                ),
                                const SizedBox(width: 8),
                                Expanded(
                                  child: SizedBox(
                                    height: 42,
                                    child: NeonBtn(
                                      color: kPurple,
                                      onTap: _pickAudioFromNotes,
                                      child: Text(
                                        _attachedAudio == null
                                            ? 'دمج صوت'
                                            : 'صوت: ${_attachedAudio!.title}',
                                        maxLines: 1,
                                        overflow: TextOverflow.ellipsis,
                                      ),
                                    ),
                                  ),
                                ),
                              ],
                            ),
                            if (_parts.isNotEmpty) ...[
                              const SizedBox(height: 8),
                              SizedBox(
                                height: 34,
                                child: ListView.builder(
                                  scrollDirection: Axis.horizontal,
                                  itemCount: _parts.length,
                                  itemBuilder: (_, i) {
                                    final p = _parts[i];
                                    return Container(
                                      margin: const EdgeInsets.only(left: 6),
                                      padding: const EdgeInsets.symmetric(
                                        horizontal: 8,
                                        vertical: 4,
                                      ),
                                      decoration: BoxDecoration(
                                        color: fade(kPanel, 0.9),
                                        borderRadius: BorderRadius.circular(8),
                                        border: Border.all(
                                          color: fade(kGold, 0.6),
                                        ),
                                      ),
                                      child: Row(
                                        mainAxisSize: MainAxisSize.min,
                                        children: [
                                          Text(
                                            '${p.startSec.toStringAsFixed(1)}s: ${p.text}',
                                            style: const TextStyle(
                                              color: kWhite,
                                              fontSize: 11,
                                            ),
                                          ),
                                          const SizedBox(width: 4),
                                          GestureDetector(
                                            onTap: () {
                                              setState(() => _parts.removeAt(i));
                                              _saveMeta();
                                            },
                                            child: const Icon(
                                              Icons.close,
                                              size: 14,
                                              color: kRed,
                                            ),
                                          ),
                                        ],
                                      ),
                                    );
                                  },
                                ),
                              ),
                            ],
                          ],
                        ),
                      ),
                    ],
                  ),
      ),
    );
  }

  Widget _buildOverlayPreview(double totalSec) {
    if (!_init || _ctrl == null || _parts.isEmpty) {
      return const SizedBox.shrink();
    }
    final cur = _ctrl!.value.position.inMilliseconds / 1000.0;
    _OverlayPart? active;
    for (final p in _parts) {
      if (cur >= p.startSec && cur <= p.startSec + p.durationSec) {
        active = p;
        break;
      }
    }
    if (active == null) return const SizedBox.shrink();
    final align = active.position == 'top'
        ? Alignment.topCenter
        : active.position == 'center'
            ? Alignment.center
            : Alignment.bottomCenter;
    return Align(
      alignment: align,
      child: Container(
        margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 28),
        padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 6),
        decoration: BoxDecoration(
          color: Colors.black54,
          borderRadius: BorderRadius.circular(8),
          border: Border.all(color: fade(kGold, 0.7)),
        ),
        child: Text(
          active.text,
          textAlign: TextAlign.center,
          style: const TextStyle(
            color: kWhite,
            fontSize: 15,
            fontWeight: FontWeight.bold,
            shadows: [Shadow(color: Colors.black, blurRadius: 6)],
          ),
        ),
      ),
    );
  }
}
<<<END>>>

<<<FILE:screens/record_screen.dart>>>
import 'dart:async';
import 'dart:io';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:path/path.dart' as p;
import 'package:record/record.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class RecordScreen extends StatefulWidget {
  const RecordScreen({super.key});
  @override
  State<RecordScreen> createState() => _RecordScreenState();
}

class _RecordScreenState extends State<RecordScreen>
    with SingleTickerProviderStateMixin {
  final AudioRecorder _recorder = AudioRecorder();
  bool _recording = false;
  bool _paused = false;
  bool _saving = false;
  Duration _elapsed = Duration.zero;
  Timer? _timer;
  String? _error;
  late final AnimationController _waveCtrl;
  String? _currentPath;
  List<Project> _projects = [];
  String? _selectedProject;

  @override
  void initState() {
    super.initState();
    _waveCtrl = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 800),
    )..repeat();
    loadProjects().then((v) {
      if (mounted) setState(() => _projects = v);
    });
  }

  Future<void> _start() async {
    try {
      final hasPerm = await _recorder.hasPermission();
      if (!hasPerm) {
        if (mounted) setState(() => _error = 'يجب السماح بصلاحية الميكروفون');
        return;
      }
      final root = await rootDir();
      final dir = Directory(p.join(root.path, 'attachments', 'audio'));
      if (!await dir.exists()) await dir.create(recursive: true);
      final fileName = 'rec_${DateTime.now().millisecondsSinceEpoch}.m4a';
      final fullPath = p.join(dir.path, fileName);

      await _recorder.start(
        const RecordConfig(encoder: AudioEncoder.aacLc),
        path: fullPath,
      );

      if (!mounted) return;
      setState(() {
        _recording = true;
        _paused = false;
        _elapsed = Duration.zero;
        _currentPath = fullPath;
        _error = null;
      });
      _timer?.cancel();
      _timer = Timer.periodic(const Duration(seconds: 1), (_) {
        if (mounted && !_paused) {
          setState(() => _elapsed += const Duration(seconds: 1));
        }
      });
    } catch (e) {
      if (mounted) setState(() => _error = 'تعذر بدء التسجيل: $e');
    }
  }

  Future<void> _togglePause() async {
    if (!_recording) return;
    try {
      if (_paused) {
        await _recorder.resume();
        if (mounted) setState(() => _paused = false);
      } else {
        await _recorder.pause();
        if (mounted) setState(() => _paused = true);
      }
    } catch (_) {}
  }

  Future<void> _stopAndSave() async {
    if (!_recording || _saving) return;
    setState(() => _saving = true);
    _timer?.cancel();
    try {
      final outPath = await _recorder.stop();
      final finalPath = outPath ?? _currentPath;
      if (finalPath == null || !File(finalPath).existsSync()) {
        if (mounted) {
          setState(() {
            _recording = false;
            _saving = false;
            _error = 'لم يتم حفظ التسجيل';
          });
        }
        return;
      }
      final root = await rootDir();
      final rel = p.relative(finalPath, from: root.path);
      final size = await File(finalPath).length();
      final now = DateTime.now();
      final note = Note(
        id: '${now.microsecondsSinceEpoch}_rec',
        title: 'تسجيل صوتي ${_fmt(_elapsed)}',
        body: p.basename(finalPath),
        type: 'audio',
        path: rel,
        ext: 'm4a',
        orig: p.basename(finalPath),
        size: size,
        projectId: _selectedProject,
        created: now,
        mod: now,
      );
      final all = await loadAll();
      all.insert(0, note);
      await saveAll(all);
      if (!mounted) return;
      Navigator.pop(context, true);
    } catch (e) {
      if (mounted) {
        setState(() {
          _error = 'فشل حفظ التسجيل: $e';
          _saving = false;
          _recording = false;
        });
      }
    }
  }

  String _fmt(Duration d) =>
      '${d.inMinutes.toString().padLeft(2, '0')}:${d.inSeconds.remainder(60).toString().padLeft(2, '0')}';

  @override
  void dispose() {
    _timer?.cancel();
    _waveCtrl.dispose();
    _recorder.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: const Text('تسجيل صوتي', style: TextStyle(color: kWhite)),
      ),
      body: SpaceBg(
        child: SafeArea(
          child: Padding(
            padding: const EdgeInsets.all(22),
            child: Column(
              children: [
                const Spacer(),
                Container(
                  width: 130,
                  height: 130,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    color: fade(_recording ? kRed : kPurple, 0.16),
                    border: Border.all(
                      color: fade(_recording ? kRed : kPurple, 0.75),
                      width: 2,
                    ),
                    boxShadow: [
                      BoxShadow(
                        color: fade(_recording ? kRed : kPurple, 0.4),
                        blurRadius: 28,
                      ),
                    ],
                  ),
                  child: Icon(
                    _recording ? Icons.mic : Icons.mic_none,
                    size: 64,
                    color: _recording ? kRed : kPurple,
                  ),
                ),
                const SizedBox(height: 20),
                Text(
                  _fmt(_elapsed),
                  style: const TextStyle(
                    color: kWhite,
                    fontSize: 34,
                    fontWeight: FontWeight.w900,
                    letterSpacing: 2,
                  ),
                ),
                const SizedBox(height: 14),
                if (_recording)
                  AnimatedBuilder(
                    animation: _waveCtrl,
                    builder: (_, __) {
                      final t = _paused ? 0 : _waveCtrl.value * pi * 2;
                      return SizedBox(
                        height: 44,
                        child: Row(
                          mainAxisAlignment: MainAxisAlignment.center,
                          children: List.generate(16, (i) {
                            final amp =
                                _paused ? 0.12 : (0.2 + (sin(t + i * 0.6) + 1) / 2 * 0.8);
                            final c = HSVColor.fromAHSV(
                              1,
                              (i * 24 + _waveCtrl.value * 180) % 360,
                              0.8,
                              1,
                            ).toColor();
                            return Container(
                              width: 5,
                              height: 10 + amp * 30,
                              margin: const EdgeInsets.symmetric(horizontal: 2.2),
                              decoration: BoxDecoration(
                                borderRadius: BorderRadius.circular(4),
                                color: c,
                                boxShadow: [
                                  BoxShadow(color: fade(c, 0.5), blurRadius: 5),
                                ],
                              ),
                            );
                          }),
                        ),
                      );
                    },
                  ),
                if (_error != null) ...[
                  const SizedBox(height: 10),
                  Text(_error!, style: const TextStyle(color: kRed)),
                ],
                if (_projects.isNotEmpty) ...[
                  const SizedBox(height: 12),
                  DropdownButton<String?>(
                    value: _selectedProject,
                    dropdownColor: kPanel,
                    hint: const Text(
                      'إضافة التسجيل لمشروع (اختياري)',
                      style: TextStyle(color: Colors.white60, fontSize: 13),
                    ),
                    items: [
                      const DropdownMenuItem<String?>(
                        value: null,
                        child: Text(
                          'بدون مشروع',
                          style: TextStyle(color: kWhite),
                        ),
                      ),
                      ..._projects.map(
                        (pr) => DropdownMenuItem<String?>(
                          value: pr.id,
                          child: Text(
                            pr.name,
                            style: const TextStyle(color: kWhite),
                          ),
                        ),
                      ),
                    ],
                    onChanged: (v) => setState(() => _selectedProject = v),
                  ),
                ],
                const Spacer(),
                if (!_recording)
                  SizedBox(
                    width: 180,
                    height: 60,
                    child: NeonBtn(
                      color: kRed,
                      pulse: true,
                      onTap: _start,
                      child: const Row(
                        mainAxisAlignment: MainAxisAlignment.center,
                        children: [
                          Icon(Icons.fiber_manual_record, color: kRed),
                          SizedBox(width: 8),
                          Text('بدء التسجيل'),
                        ],
                      ),
                    ),
                  )
                else
                  Row(
                    children: [
                      Expanded(
                        child: SizedBox(
                          height: 56,
                          child: NeonBtn(
                            color: kGold,
                            onTap: _togglePause,
                            child: Text(_paused ? 'استئناف' : 'إيقاف مؤقت'),
                          ),
                        ),
                      ),
                      const SizedBox(width: 10),
                      Expanded(
                        child: SizedBox(
                          height: 56,
                          child: NeonBtn(
                            color: kGreen,
                            pulse: _saving,
                            onTap: _stopAndSave,
                            child: Text(_saving ? 'جارٍ الحفظ...' : 'حفظ التسجيل'),
                          ),
                        ),
                      ),
                    ],
                  ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
<<<END>>>

<<<FILE:screens/projects_screen.dart>>>
import 'package:flutter/material.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';

class ProjectsScreen extends StatefulWidget {
  const ProjectsScreen({super.key});
  @override
  State<ProjectsScreen> createState() => _ProjectsScreenState();
}

class _ProjectsScreenState extends State<ProjectsScreen> {
  List<Project> projects = [];
  List<Note> notes = [];
  bool loading = true;

  static const _colors = [
    '#22E6FF',
    '#A855F7',
    '#B7FF35',
    '#FFC857',
    '#FF873D',
    '#FF202A',
  ];

  @override
  void initState() {
    super.initState();
    _refresh();
  }

  Future<void> _refresh() async {
    final pList = await loadProjects();
    final nList = await loadAll();
    if (!mounted) return;
    setState(() {
      projects = pList;
      notes = nList;
      loading = false;
    });
  }

  Future<void> _createOrEdit([Project? existing]) async {
    final nameCtrl = TextEditingController(text: existing?.name ?? '');
    String colorHex = existing?.color ?? _colors.first;

    final ok = await showDialog<bool>(
      context: context,
      builder: (c) => StatefulBuilder(
        builder: (ctx, setS) => AlertDialog(
          backgroundColor: kPanel,
          title: Text(
            existing == null ? 'مشروع جديد' : 'تعديل المشروع',
            style: const TextStyle(color: kWhite),
          ),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              TextField(
                controller: nameCtrl,
                style: const TextStyle(color: kWhite),
                decoration: const InputDecoration(
                  hintText: 'اسم المشروع...',
                  hintStyle: TextStyle(color: Colors.white54),
                ),
              ),
              const SizedBox(height: 12),
              Wrap(
                spacing: 8,
                children: _colors.map((h) {
                  final selected = colorHex == h;
                  final col = hexColor(h);
                  return GestureDetector(
                    onTap: () => setS(() => colorHex = h),
                    child: Container(
                      width: 32,
                      height: 32,
                      decoration: BoxDecoration(
                        color: col,
                        shape: BoxShape.circle,
                        border: Border.all(
                          color: selected ? kWhite : Colors.transparent,
                          width: 2.5,
                        ),
                      ),
                    ),
                  );
                }).toList(),
              ),
            ],
          ),
          actions: [
            TextButton(
              onPressed: () => Navigator.pop(c, false),
              child: const Text('إلغاء', style: TextStyle(color: kCyan)),
            ),
            TextButton(
              onPressed: () => Navigator.pop(c, true),
              child: const Text('حفظ', style: TextStyle(color: kGreen)),
            ),
          ],
        ),
      ),
    );

    if (ok != true) return;
    final name = nameCtrl.text.trim();
    if (name.isEmpty) return;

    final list = List<Project>.from(projects);
    if (existing == null) {
      final now = DateTime.now();
      list.insert(
        0,
        Project(
          id: '${now.microsecondsSinceEpoch}_pr',
          name: name,
          color: colorHex,
          created: now,
          mod: now,
        ),
      );
    } else {
      final i = list.indexWhere((x) => x.id == existing.id);
      if (i >= 0) {
        list[i] = existing.cp(n: name, c: colorHex);
      }
    }
    await saveProjects(list);
    if (mounted) setState(() => projects = list);
  }

  Future<void> _delete(Project pr) async {
    final ok = await showDialog<bool>(
      context: context,
      builder: (c) => AlertDialog(
        backgroundColor: kPanel,
        title: const Text('حذف المشروع', style: TextStyle(color: kWhite)),
        content: Text(
          'حذف "${pr.name}"؟ لن يتم حذف العناصر نفسها.',
          style: const TextStyle(color: Colors.white70),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(c, false),
            child: const Text('إلغاء', style: TextStyle(color: kCyan)),
          ),
          TextButton(
            onPressed: () => Navigator.pop(c, true),
            child: const Text('حذف', style: TextStyle(color: kRed)),
          ),
        ],
      ),
    );
    if (ok != true) return;

    final newProjects = projects.where((x) => x.id != pr.id).toList();
    await saveProjects(newProjects);

    final updatedNotes = notes
        .map((n) => n.projectId == pr.id ? n.cp(pid: '') : n)
        .toList();
    await saveAll(updatedNotes);

    if (mounted) {
      setState(() {
        projects = newProjects;
        notes = updatedNotes;
      });
    }
  }

  Future<void> _openProject(Project pr) async {
    await showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      backgroundColor: kPanel,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(24)),
      ),
      builder: (sheet) {
        final items = notes.where((n) => n.projectId == pr.id).toList();
        return DraggableScrollableSheet(
          expand: false,
          initialChildSize: 0.65,
          maxChildSize: 0.9,
          builder: (_, scrollCtrl) => Padding(
            padding: const EdgeInsets.all(16),
            child: Column(
              children: [
                Row(
                  children: [
                    Icon(Icons.folder, color: hexColor(pr.color), size: 28),
                    const SizedBox(width: 8),
                    Expanded(
                      child: Text(
                        pr.name,
                        style: const TextStyle(
                          color: kWhite,
                          fontSize: 19,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ),
                    Text(
                      '${items.length} عنصر',
                      style: const TextStyle(color: Colors.white60, fontSize: 12),
                    ),
                  ],
                ),
                const SizedBox(height: 12),
                Expanded(
                  child: items.isEmpty
                      ? const Center(
                          child: Text(
                            'المشروع فارغ — أضف عناصر من القائمة الرئيسية',
                            style: TextStyle(color: Colors.white54),
                          ),
                        )
                      : ListView.builder(
                          controller: scrollCtrl,
                          itemCount: items.length,
                          itemBuilder: (_, i) {
                            final n = items[i];
                            final c = colorForType(n.type);
                            return ListTile(
                              leading: Icon(iconForType(n.type), color: c),
                              title: Text(
                                n.title.isEmpty ? 'بدون عنوان' : n.title,
                                style: const TextStyle(color: kWhite),
                              ),
                              subtitle: Text(
                                n.type == 'text'
                                    ? n.body
                                    : (n.orig ?? n.displayExt),
                                maxLines: 1,
                                overflow: TextOverflow.ellipsis,
                                style: const TextStyle(color: Colors.white54),
                              ),
                              trailing: IconButton(
                                icon: const Icon(Icons.remove_circle,
                                    color: kRed),
                                onPressed: () async {
                                  final upd = n.cp(pid: '');
                                  final all = await loadAll();
                                  final idx = all.indexWhere((x) => x.id == n.id);
                                  if (idx >= 0) {
                                    all[idx] = upd;
                                    await saveAll(all);
                                  }
                                  if (mounted) {
                                    Navigator.pop(sheet);
                                    _refresh();
                                  }
                                },
                              ),
                            );
                          },
                        ),
                ),
              ],
            ),
          ),
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: const Text('المشاريع', style: TextStyle(color: kWhite)),
        actions: [
          IconButton(
            onPressed: () => _createOrEdit(),
            icon: const Icon(Icons.add, color: kGreen),
          ),
        ],
      ),
      body: SpaceBg(
        child: loading
            ? const Center(child: CircularProgressIndicator(color: kCyan))
            : projects.isEmpty
                ? Center(
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: [
                        const Icon(Icons.folder_special,
                            color: kGold, size: 64),
                        const SizedBox(height: 12),
                        const Text(
                          'لا توجد مشاريع بعد',
                          style: TextStyle(color: Colors.white70),
                        ),
                        const SizedBox(height: 12),
                        SizedBox(
                          height: 46,
                          child: NeonBtn(
                            color: kGreen,
                            onTap: () => _createOrEdit(),
                            child: const Text('إنشاء أول مشروع'),
                          ),
                        ),
                      ],
                    ),
                  )
                : ListView.builder(
                    padding: const EdgeInsets.all(14),
                    itemCount: projects.length,
                    itemBuilder: (_, i) {
                      final pr = projects[i];
                      final col = hexColor(pr.color);
                      final count =
                          notes.where((n) => n.projectId == pr.id).length;
                      return Container(
                        margin: const EdgeInsets.only(bottom: 10),
                        decoration: BoxDecoration(
                          color: fade(kPanel, 0.9),
                          borderRadius: BorderRadius.circular(14),
                          border: Border.all(color: fade(col, 0.5)),
                        ),
                        child: ListTile(
                          onTap: () => _openProject(pr),
                          leading: Container(
                            width: 44,
                            height: 44,
                            decoration: BoxDecoration(
                              color: fade(col, 0.18),
                              borderRadius: BorderRadius.circular(10),
                              border: Border.all(color: fade(col, 0.6)),
                            ),
                            child: Icon(Icons.folder, color: col),
                          ),
                          title: Text(
                            pr.name,
                            style: const TextStyle(
                              color: kWhite,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                          subtitle: Text(
                            '$count عنصر',
                            style: const TextStyle(
                              color: Colors.white54,
                              fontSize: 12,
                            ),
                          ),
                          trailing: PopupMenuButton<String>(
                            color: kPanel,
                            icon: const Icon(Icons.more_vert, color: Colors.white70),
                            onSelected: (v) {
                              if (v == 'edit') _createOrEdit(pr);
                              if (v == 'del') _delete(pr);
                            },
                            itemBuilder: (_) => const [
                              PopupMenuItem(
                                value: 'edit',
                                child: Text('تعديل الاسم واللون'),
                              ),
                              PopupMenuItem(
                                value: 'del',
                                child: Text('حذف',
                                    style: TextStyle(color: kRed)),
                              ),
                            ],
                          ),
                        ),
                      );
                    },
                  ),
      ),
      floatingActionButton: FloatingActionButton(
        backgroundColor: kGreen,
        onPressed: () => _createOrEdit(),
        child: const Icon(Icons.create_new_folder, color: kBg),
      ),
    );
  }
}
<<<END>>>

<<<FILE:screens/code_screen.dart>>>
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:open_filex/open_filex.dart';
import '../app_theme.dart';
import '../models.dart';
import '../neon_btn.dart';
import '../space_bg.dart';
import '../storage.dart';
import '../tts_helper.dart';

class CodeScreen extends StatefulWidget {
  final Note? note;
  const CodeScreen({super.key, this.note});
  @override
  State<CodeScreen> createState() => _CodeScreenState();
}

class _CodeScreenState extends State<CodeScreen> {
  late TextEditingController titleCtrl;
  late TextEditingController codeCtrl;
  Note? note;
  CodeLang _selectedLang = kCodeLangs.first;
  String _langQuery = '';
  bool _reading = false;
  bool _saving = false;

  @override
  void initState() {
    super.initState();
    note = widget.note;
    final text = note?.body ?? '';
    final ext = note?.ext ?? detectLangExt(text);
    final found = kCodeLangs.where((l) => l.ext == ext).toList();
    if (found.isNotEmpty) _selectedLang = found.first;
    titleCtrl = TextEditingController(text: note?.title ?? '');
    codeCtrl = TextEditingController(text: text);
  }

  Future<void> _save({bool asFile = false}) async {
    if (_saving) return;
    final code = codeCtrl.text;
    if (code.trim().isEmpty) return;
    setState(() => _saving = true);
    try {
      final now = DateTime.now();
      String? relPath = note?.path;
      int? fileSize = note?.size;

      if (asFile) {
        relPath = await saveCodeAsFile(code, _selectedLang.ext);
        final abs = await resolvePath(relPath);
        fileSize = await File(abs).length();
      }

      final updated = Note(
        id: note?.id ?? '${now.microsecondsSinceEpoch}_code',
        title: titleCtrl.text.trim().isEmpty
            ? 'كود ${_selectedLang.name}'
            : titleCtrl.text.trim(),
        body: code,
        type: 'code',
        path: relPath,
        ext: _selectedLang.ext,
        orig: 'code.${_selectedLang.ext}',
        size: fileSize ?? code.length,
        fav: note?.fav ?? false,
        projectId: note?.projectId,
        created: note?.created ?? now,
        mod: now,
      );

      final all = await loadAll();
      final idx = all.indexWhere((n) => n.id == updated.id);
      if (idx < 0) {
        all.insert(0, updated);
      } else {
        all[idx] = updated;
      }
      await saveAll(all);
      if (mounted) {
        setState(() => note = updated);
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text(
              asFile
                  ? 'تم حفظ الكود كملف .${_selectedLang.ext}'
                  : 'تم حفظ الكود في الملاحظات',
            ),
          ),
        );
      }
    } finally {
      if (mounted) setState(() => _saving = false);
    }
  }

  Future<void> _readAloud() async {
    if (_reading) {
      await TtsHelper.stop();
      if (mounted) setState(() => _reading = false);
      return;
    }
    final text = codeCtrl.text.trim();
    if (text.isEmpty) return;
    setState(() => _reading = true);
    await TtsHelper.speak(text, rate: 0.55);
    if (mounted) setState(() => _reading = false);
  }

  Future<void> _autoDetectLang() async {
    final ext = detectLangExt(codeCtrl.text);
    final found = kCodeLangs.where((l) => l.ext == ext).toList();
    if (found.isNotEmpty) {
      setState(() => _selectedLang = found.first);
    }
  }

  List<TextSpan> _highlight(String code, Color base, Color keyword, Color str) {
    final keywords = {
      'import', 'class', 'void', 'final', 'const', 'var', 'if', 'else',
      'for', 'while', 'return', 'async', 'await', 'try', 'catch', 'def',
      'function', 'let', 'const', 'public', 'private', 'static', 'fun',
      'package', 'func', 'fn', 'select', 'from', 'where'
    };
    final spans = <TextSpan>[];
    final pattern = RegExp(
      r'''(\/\/[^\n]*)|('(?:[^'\\]|\\.)*'|"(?:[^"\\]|\\.)*")|\b([A-Za-z_][A-Za-z0-9_]*)\b''',
    );
    int last = 0;
    for (final m in pattern.allMatches(code)) {
      if (m.start > last) {
        spans.add(TextSpan(text: code.substring(last, m.start), style: TextStyle(color: base)));
      }
      final full = m.group(0)!;
      if (m.group(1) != null) {
        spans.add(TextSpan(
          text: full,
          style: TextStyle(color: fade(kWhite, 0.45), fontStyle: FontStyle.italic),
        ));
      } else if (m.group(2) != null) {
        spans.add(TextSpan(text: full, style: TextStyle(color: str)));
      } else if (m.group(3) != null && keywords.contains(full)) {
        spans.add(TextSpan(
          text: full,
          style: TextStyle(color: keyword, fontWeight: FontWeight.bold),
        ));
      } else {
        spans.add(TextSpan(text: full, style: TextStyle(color: base)));
      }
      last = m.end;
    }
    if (last < code.length) {
      spans.add(TextSpan(text: code.substring(last), style: TextStyle(color: base)));
    }
    return spans;
  }

  @override
  void dispose() {
    TtsHelper.stop();
    titleCtrl.dispose();
    codeCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final langColor = hexColor(_selectedLang.color);
    final filtered = kCodeLangs
        .where((l) =>
            l.name.toLowerCase().contains(_langQuery.toLowerCase()) ||
            l.ext.toLowerCase().contains(_langQuery.toLowerCase()))
        .toList();

    return Scaffold(
      backgroundColor: kBg,
      appBar: AppBar(
        backgroundColor: kPanel,
        foregroundColor: kWhite,
        title: const Text('منطقة الأكواد', style: TextStyle(color: kWhite)),
        actions: [
          IconButton(
            onPressed: _readAloud,
            icon: Icon(_reading ? Icons.stop_circle : Icons.volume_up, color: kGold),
            tooltip: 'قراءة الكود صوتيًا',
          ),
          IconButton(
            onPressed: () async {
              await Clipboard.setData(ClipboardData(text: codeCtrl.text));
              if (mounted) {
                ScaffoldMessenger.of(context).showSnackBar(
                  const SnackBar(content: Text('تم نسخ الكود')),
                );
              }
            },
            icon: const Icon(Icons.copy, color: kCyan),
          ),
          if (note?.path != null && note!.path!.isNotEmpty)
            IconButton(
              onPressed: () async {
                final abs = await resolvePath(note!.path);
                if (File(abs).existsSync()) await OpenFilex.open(abs);
              },
              icon: const Icon(Icons.open_in_new, color: kGreen),
            ),
        ],
      ),
      body: SpaceBg(
        child: SafeArea(
          child: Padding(
            padding: const EdgeInsets.all(12),
            child: Column(
              children: [
                TextField(
                  controller: titleCtrl,
                  style: const TextStyle(
                    color: kWhite,
                    fontSize: 18,
                    fontWeight: FontWeight.bold,
                  ),
                  decoration: InputDecoration(
                    hintText: 'اسم الملف / العنوان...',
                    hintStyle: TextStyle(color: fade(kWhite, 0.4)),
                    filled: true,
                    fillColor: fade(kPanel, 0.85),
                    enabledBorder: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(12),
                      borderSide: BorderSide(color: fade(langColor, 0.5)),
                    ),
                    focusedBorder: OutlineInputBorder(
                      borderRadius: BorderRadius.circular(12),
                      borderSide: BorderSide(color: langColor, width: 2),
                    ),
                  ),
                ),
                const SizedBox(height: 8),
                Row(
                  children: [
                    Expanded(
                      child: TextField(
                        onChanged: (v) => setState(() => _langQuery = v),
                        style: const TextStyle(color: kWhite, fontSize: 13),
                        decoration: InputDecoration(
                          hintText: 'ابحث عن لغة برمجة...',
                          hintStyle: TextStyle(color: fade(kWhite, 0.4)),
                          prefixIcon: const Icon(Icons.search, color: kCyan, size: 18),
                          isDense: true,
                          filled: true,
                          fillColor: fade(kPanel, 0.8),
                          enabledBorder: OutlineInputBorder(
                            borderRadius: BorderRadius.circular(10),
                            borderSide: BorderSide(color: fade(kCyan, 0.35)),
                          ),
                          focusedBorder: OutlineInputBorder(
                            borderRadius: BorderRadius.circular(10),
                            borderSide: const BorderSide(color: kCyan),
                          ),
                        ),
                      ),
                    ),
                    const SizedBox(width: 6),
                    IconButton(
                      onPressed: _autoDetectLang,
                      icon: const Icon(Icons.auto_awesome, color: kGold),
                      tooltip: 'اكتشاف اللغة تلقائيًا',
                    ),
                  ],
                ),
                const SizedBox(height: 6),
                SizedBox(
                  height: 34,
                  child: ListView.builder(
                    scrollDirection: Axis.horizontal,
                    itemCount: filtered.length,
                    itemBuilder: (_, i) {
                      final l = filtered[i];
                      final selected = l.ext == _selectedLang.ext;
                      final c = hexColor(l.color);
                      return Padding(
                        padding: const EdgeInsets.only(left: 6),
                        child: GestureDetector(
                          onTap: () => setState(() => _selectedLang = l),
                          child: Container(
                            padding: const EdgeInsets.symmetric(
                              horizontal: 10,
                              vertical: 4,
                            ),
                            alignment: Alignment.center,
                            decoration: BoxDecoration(
                              color: selected ? fade(c, 0.28) : fade(kPanel, 0.8),
                              borderRadius: BorderRadius.circular(8),
                              border: Border.all(
                                color: fade(c, selected ? 1.0 : 0.45),
                                width: selected ? 1.8 : 1.0,
                              ),
                            ),
                            child: Text(
                              '${l.name} .${l.ext}',
                              style: TextStyle(
                                color: selected ? kWhite : fade(kWhite, 0.75),
                                fontSize: 12,
                                fontWeight:
                                    selected ? FontWeight.bold : FontWeight.normal,
                              ),
                            ),
                          ),
                        ),
                      );
                    },
                  ),
                ),
                const SizedBox(height: 8),
                Expanded(
                  child: Container(
                    decoration: BoxDecoration(
                      color: fade(Color(0xFF070B14), 0.95),
                      borderRadius: BorderRadius.circular(14),
                      border: Border.all(color: fade(langColor, 0.55)),
                    ),
                    padding: const EdgeInsets.all(10),
                    child: SingleChildScrollView(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.stretch,
                        children: [
                          TextField(
                            controller: codeCtrl,
                            maxLines: null,
                            keyboardType: TextInputType.multiline,
                            onChanged: (_) => setState(() {}),
                            cursorColor: langColor,
                            style: const TextStyle(
                              color: kWhite,
                              fontSize: 14,
                              height: 1.5,
                              fontFamily: 'monospace',
                            ),
                            decoration: InputDecoration(
                              hintText: 'الصق الكود أو اكتبه هنا...',
                              hintStyle: TextStyle(color: fade(kWhite, 0.35)),
                              border: InputBorder.none,
                            ),
                          ),
                          if (codeCtrl.text.isNotEmpty) ...[
                            const Divider(color: Colors.white24, height: 18),
                            const Text(
                              'معاينة تلوين الكود:',
                              style: TextStyle(color: Colors.white54, fontSize: 11),
                            ),
                            const SizedBox(height: 6),
                            SelectableText.rich(
                              TextSpan(
                                children: _highlight(
                                  codeCtrl.text,
                                  kWhite,
                                  langColor,
                                  kGreen,
                                ),
                              ),
                              style: const TextStyle(
                                fontSize: 13,
                                fontFamily: 'monospace',
                                height: 1.5,
                              ),
                            ),
                          ],
                        ],
                      ),
                    ),
                  ),
                ),
                const SizedBox(height: 8),
                Row(
                  children: [
                    Expanded(
                      child: SizedBox(
                        height: 46,
                        child: NeonBtn(
                          color: kGreen,
                          pulse: _saving,
                          onTap: () => _save(asFile: false),
                          child: const Text('حفظ كملاحظة'),
                        ),
                      ),
                    ),
                    const SizedBox(width: 8),
                    Expanded(
                      child: SizedBox(
                        height: 46,
                        child: NeonBtn(
                          color: kCyan,
                          pulse: _saving,
                          onTap: () => _save(asFile: true),
                          child: Text('حفظ كملف .${_selectedLang.ext}'),
                        ),
                      ),
                    ),
                  ],
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
<<<END>>>
