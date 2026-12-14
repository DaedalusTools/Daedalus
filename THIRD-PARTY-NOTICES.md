# Daedalus Third-Party Notices

Daedalus is distributed with or depends on the following third-party software.
The distributed application retains the applicable component notices, metadata,
and license files in its `licenses` and `runtime` directories.

## AngelScript 2.39.0

Copyright (c) 2003-2026 Andreas Jonsson.

The AngelScript license is the zlib/libpng license:

This software is provided 'as-is', without any express or implied warranty.
In no event will the authors be held liable for any damages arising from the
use of this software.

Permission is granted to anyone to use this software for any purpose, including
commercial applications, and to alter it and redistribute it freely, subject
to the following restrictions:

1. The origin of this software must not be misrepresented; you must not claim
   that you wrote the original software. If you use this software in a product,
   an acknowledgment in the product documentation would be appreciated but is
   not required.
2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.

The original version of this library is available at
<http://www.angelcode.com/angelscript/>.

## Python 3.13.9

Python is distributed under the Python Software Foundation License and includes
third-party notices. The complete license text and runtime package metadata are
retained in `runtime\LICENSE.txt` and
`runtime\site-packages\*.dist-info\licenses` in packaged distributions.

## Python dependencies

- vpk 1.4.0: MIT License.
- Pillow 12.0.0: MIT-CMU License and bundled dependency licenses.
- srctools 2.6.0: MIT License.
- Trio 0.27.0: MIT License or Apache License 2.0.
- Included Python dependencies and their bundled license metadata are retained
  in `runtime\site-packages\*.dist-info`, including any `licenses` subdirectories.

## HammerAddons

Copyright and authorship remain with TeamSpen210 and the HammerAddons contributors.
HammerAddons is distributed by Daedalus under explicit written permission granted
by TeamSpen210. Only the pinned upstream `src` and `transforms` directories, and
their generated Portal 2 FGD output, are distributed with Daedalus; the remainder
of the upstream repository is not included.

This notice records the separate permission grant. It does not state or imply
that HammerAddons is in the public domain or licensed under a license chosen by
DaedalusTools.

## nlohmann/json 3.11.3

Copyright (c) 2013-2023 Niels Lohmann.

MIT License:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## stb_image

Copyright (c) 2017 Sean Barrett.

The vendored stb_image header is available under either the MIT License reproduced
below or the public-domain dedication reproduced below.

MIT License:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Public-domain alternative:

This software is free and unencumbered software released into the public domain.
Anyone is free to copy, modify, publish, use, compile, sell, or distribute this
software, either in source code form or as a compiled binary, for any purpose,
commercial or non-commercial, and by any means.

In jurisdictions that recognize copyright laws, the author or authors of this
software dedicate any and all copyright interest in the software to the public
domain. This dedication is made in perpetuity. We make this dedication for the
benefit of the public at large and to the detriment of our heirs and successors.
We intend this dedication to be an overt act of relinquishment in perpetuity of
all present and future rights under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN
ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## MinGW-w64 runtime and winpthreads

The MinGW-w64 runtime components are provided under the applicable notices
preserved in the distributed application. With exception of certain parts
prominently marked as public domain, BSD, or LGPL, components are provided under
the Zope Public License (ZPL) Version 2.1.

Copyright (c) 2009-2013 by the MinGW-w64 project.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the accompanying copyright notice,
   this list of conditions, and the following disclaimer.
2. Redistributions in binary form must reproduce the accompanying copyright
   notice, this list of conditions, and the following disclaimer in the
   documentation and/or other materials provided with the distribution.
3. Names of the copyright holders must not be used to endorse or promote
   products derived from this software without prior written permission.
4. Distribution and use do not grant rights to use MinGW-w64 service marks or
   trademarks outside a separate agreement.
5. Modified files must carry prominent notices stating that they were changed
   and the date of the change.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDERS OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF
THE POSSIBILITY OF SUCH DAMAGE.

winpthreads Copyright (c) 2011 by the MinGW-w64 project; portions are derived
from Lockless Inc.'s Posix Threads library for Microsoft Windows.

Copyright (c) 2010 Lockless Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

- The above copyright notice and this list of conditions must be retained.
- Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions, and the following disclaimer in the documentation
  and/or other materials provided with the distribution.
- Neither the name of Lockless Inc. nor the names of contributors may be used
  to endorse or promote products derived from this software without specific
  prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF
THE POSSIBILITY OF SUCH DAMAGE.

## GCC runtime libraries

GCC runtime libraries (`libgcc` and `libstdc++`) are subject to GNU GPL version
3 with the GCC Runtime Library Exception, permitting eligible compiled
independent modules to be conveyed under the distributor's chosen terms.

The GCC Runtime Library Exception, Version 3.1, 31 March 2009:

This exception applies to a given file or library when that file or library
bears a notice stating that it is governed by GPLv3 together with this exception.

When GCC is used to compile a program, certain GCC header files and runtime
libraries may be combined with independent modules. The exception permits
propagation of eligible Target Code formed by combining the runtime library
with independent modules even if such propagation would otherwise violate
GPLv3, provided that all Target Code was generated by an eligible Compilation
Process. The availability of this exception does not affect the licensing of
the independent modules or weaken their own copyleft obligations.

Copyright (C) 2009 Free Software Foundation, Inc.

Full text:
<https://www.gnu.org/licenses/gcc-exception-3.1.html>
