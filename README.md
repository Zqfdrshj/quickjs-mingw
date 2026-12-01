<h1>quickjs-mingw</h1>

<p>
<strong>quickjs-mingw</strong> is a MinGW-compatible port of the
<a href="https://github.com/bellard/quickjs">QuickJS JavaScript engine</a>,
based on QuickJS version <strong>2025-09-13</strong>.
</p>

<p>
It provides the QuickJS interpreter, JavaScript compiler, static library
and test runner for native Windows applications built with MinGW-w64.
</p>

<h2>Build targets</h2>

<ul>
<li><code>qjs.exe</code> — QuickJS command-line interpreter</li>
<li><code>qjsc.exe</code> — JavaScript-to-C compiler</li>
<li><code>libquickjs.a</code> — static library for embedding QuickJS</li>
<li><code>run-test262.exe</code> — ECMAScript Test262 runner</li>
</ul>

<h2>Building with MSYS2</h2>

<p>
Open an MSYS2 MinGW64 shell and run:
</p>

<pre><code>git clone https://github.com/Zqfdrshj/quickjs-mingw.git
cd quickjs-mingw
make</code></pre>

<p>
When the <code>MSYSTEM</code> environment variable is detected, the
Makefile automatically enables the Windows build configuration and
produces Windows executables.
</p>

<h2>Cross-compiling from Linux</h2>

<p>
Install a MinGW-w64 cross-compiler, enable <code>CONFIG_WIN32</code> in
the Makefile and build the project:
</p>

<pre><code>make CONFIG_WIN32=y</code></pre>

<p>
The default 64-bit cross-compiler prefix is:
</p>

<pre><code>x86_64-w64-mingw32-</code></pre>

<p>
A 32-bit build can be produced by additionally enabling
<code>CONFIG_M32</code>, which uses the
<code>i686-w64-mingw32-</code> toolchain prefix.
</p>

<h2>Embedding</h2>

<p>
Include the QuickJS headers in your C or C++ project and link against
<code>libquickjs.a</code>. The library contains the QuickJS runtime,
standard library helpers, regular expression engine, Unicode support
and utility functions.
</p>

<h2>Optional configuration</h2>

<ul>
<li><code>CONFIG_LTO=y</code> — enable link-time optimization</li>
<li><code>CONFIG_M32=y</code> — build for 32-bit Windows</li>
<li><code>CONFIG_WERROR=y</code> — treat compiler warnings as errors</li>
<li><code>CONFIG_ASAN=y</code> — enable AddressSanitizer</li>
<li><code>CONFIG_UBSAN=y</code> — enable UndefinedBehaviorSanitizer</li>
</ul>

<h2>Runtime dependency</h2>

<p>
Depending on the MinGW-w64 toolchain configuration, generated
executables may require <code>libwinpthread-1.dll</code> to be placed
beside the executable or available in the system path.
</p>

<h2>Upstream</h2>

<p>
QuickJS was created by Fabrice Bellard and Charlie Gordon. This
repository maintains a Windows and MinGW-oriented version and is not
the official upstream QuickJS repository.
</p>

<h2>License</h2>

<p>
QuickJS is distributed under the MIT License. See the repository license
files for the complete terms.
</p>
