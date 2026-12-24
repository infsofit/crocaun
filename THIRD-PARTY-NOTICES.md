# Third-party notices

crocaun is released under the MIT License (see [LICENSE](LICENSE)). It is built on, and ships together with, the following
work by other people. Their licenses stay with them; the full texts are in each project's repository.

| Component | Use | License |
|---|---|---|
| [croc](https://github.com/schollz/croc) v10.0.12 (Zack Scholl and contributors), with the small patch in `patches/` | file-transfer engine compiled into the program | MIT |
| [lxn/walk](https://github.com/lxn/walk), [lxn/win](https://github.com/lxn/win) | Windows GUI | BSD 3-Clause |
| golang.org/x/... (sys, crypto, net, ...) and other Go dependencies of croc | libraries | BSD 3-Clause / MIT / Apache-2.0 (see `go.sum` and each module) |
| [uaofiau/crocau](https://github.com/uaofiau/crocau) | crocaun started as a fork of this GUI wrapper | the upstream repository does not state a license (it only notes that croc is MIT) |

If you redistribute a build of crocaun.exe, keep the MIT notices of croc and the BSD notices of the GUI libraries with it
(this file and `LICENSE` are enough as a starting point).
