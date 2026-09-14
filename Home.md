Welcome to the JET wiki!

JET: The Flutter-to-Jaspr Transpiler
Welcome to the JET documentation! JET is an advanced AST-based compiler that transpiles Flutter widget trees into lightweight, SEO-friendly HTML and Tailwind CSS via [Jaspr](https://pub.dev/packages/jaspr). It allows you to build for the web without the heavy payload of CanvasKit or Flutter Web's Canvas renderer.

📚 Table of Contents
Core Architecture
CLI Commands
Annotations & Extensions (DX)
The Poison Sniffer
Advanced UI Mappings
Testing & CI/CD
1. Core Architecture
To solve the massive memory footprint typical of DOM-tree representations, JET uses a Disk-Backed Intermediate Representation (IR). Instead of holding thousands of elements in RAM, the compiler uses a staging directory (.jet_cache/) and runs a 3-Step Pipeline:

Step 1: Raw AST Emitter (Speed): JET parses the Flutter AST and emits raw Jaspr code with raw CSS strings to .jet_cache/raw/.
Step 2: Tailwind Optimizer (Accuracy): JET reads the raw directory and uses a regex-based mapping dictionary to optimize raw CSS (e.g., display: flex;) into minimal Tailwind classes (e.g., flex).
Step 3: Poison Sniffer & Promotion: JET scans the optimized files for mobile-only dependencies. If the file is clean, it promotes it to its final destination in your Jaspr web directory.
2. CLI Commands
The jet CLI is the control center for your transpilation pipeline:

jet init: Scaffolds the workspace, configures pubspec.yaml, and automatically adds .jet_cache/ to .gitignore.
jet build: Runs the 3-step compilation pipeline, streaming output to the cache and syncing verified files to the final directory. Uses incremental hashing to only build what changed.
jet serve: Boots the local Jaspr development server.
jet lint: Runs the Architectural Linter (Poison Sniffer) without building.
jet clean: Wipes the .jet_cache/ directory to force a fresh build.
3. Annotations & Extensions (DX)
JET provides tools to help you take fine-grained control over the generated HTML.

.asWeb()
Forces semantic HTML tags and custom Tailwind classes onto a Flutter widget.

dart

// Flutter
Text('Welcome to JET').asWeb(tag: 'h1', classes: 'text-brand-blue');
// Compiles to Jaspr:
h1(classes: 'text-brand-blue', [text('Welcome to JET')]);
@JetRoute
Automatically generates Jaspr routing configurations from Flutter screens.

dart

@JetRoute(path: '/about', title: 'About Us')
class AboutPage extends StatelessWidget { ... }
@JetFallback (The Safety Valve)
If you are using a complex custom Flutter widget that cannot be transpiled via the AST, you can provide a direct Jaspr component fallback.

dart

@JetFallback(MyNativeJasprVideoPlayer())
class MyComplexVideoWidget extends StatelessWidget { ... }
@client Auto-Promotion
If JET detects a StatefulWidget or interactive widgets (like ElevatedButton, TextField, or Switch), it automatically annotates the generated Jaspr component with @client so it hydrates interactively on the web.

4. The Poison Sniffer
The Poison Sniffer is JET's architectural linter. It guarantees that mobile-only code doesn't crash your web build. It flags:

P-001: package:flutter imports inside pure logic/state files.
P-002: Mobile navigation (Navigator.push, context.go) leaking into UI files.
P-003: Platform plugins lacking web support (e.g., shared_preferences, path_provider). The sniffer will suggest Web Equivalents (like window.localStorage).
P-004: Heavy asynchronous logic (like API calls) executed directly inside setState.
5. Advanced UI Mappings (Phase 2)
JET translates complex Flutter mechanics into CSS-native equivalents for maximum performance:

Slivers & CustomScrollView: Mapped to advanced Flexbox/Grid layouts. SliverAppBar automatically receives sticky top-0 z-50 CSS classes to pin to the top of the browser.
Scroll Physics:
BouncingScrollPhysics() → CSS overscroll-contain
ClampingScrollPhysics() → CSS overscroll-none
PageScrollPhysics() → CSS Scroll-Snap API (snap-y snap-mandatory)
(Note: Gesture mapping, implicit animations, and Riverpod/Router bridges are actively being mapped in Phase 3).

6. Testing & CI/CD
JET enforces absolute visual correctness using a fully automated headless testing pipeline.

Puppeteer Visual Cross-Checking During CI, a Puppeteer script (visual_cross_check_test.dart) boots both the Flutter Web app and the transpiled Jaspr Web app in a headless Chrome browser. It takes screenshots of both and runs a strict pixel-by-pixel diffing algorithm. If the visual difference exceeds 0.01%, the CI pipeline fails.

GitHub Actions The .github/workflows/test.yml workflow enforces standard ecosystem rules on every PR:

Validates all formatting (dart format --set-exit-if-changed).
Runs the static analyzer (dart analyze --fatal-infos).
Executes the AST generation unit tests and Golden Tests.
Performs a dart pub publish --dry-run to ensure publish readiness.