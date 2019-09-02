profiling is a form of dynamic program analysis measures

* valgrind
* Asan
* UBSan

**valgrind**

--tool=callgrind
kcachegrind

**UBSan**

_gcc flag_
* -fsanitize=undefined|thread


**Debugger**
_``GDB-frontend``_
* DDD
* KDbg


**GDB**

_flags_
* -p attach to linux process
* --core=<corefile>

_Operations_

* Conditional break: condition <break_number> n==0
* watch - set some variable on control
* tread - operation with thread
