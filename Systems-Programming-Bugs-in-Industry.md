## 小心!
下面是所有導致系統崩潰的著名 bug 。如果您想使用它們提供的任何啟動器代碼進行試驗，請小心，因為您可能會丟失重要的文件，甚至系統的可用性。

在課程開始的時候，你可能無法理解其中的很多內容。隨著我們的深入，越來越多的漏洞將變得清晰。系統編程不需要只用 C 語言!

## 基本內存 / C bug
[Vulnerabilities in IOHIDeous, Mac OS X](https://siguza.github.io/IOHIDeous/)
[Heartbleed](https://xkcd.com/1354/)
[PHP Memory Bug ](https://www.inulledmyself.com/2015/05/exploiting-memory-corruption-bugs-in.html)--請不要使用 PHP 

["Cloudbleed"](https://bugs.chromium.org/p/project-zero/issues/detail?id=1139)

## 著名的競爭條件
[Making money on digital ocean,](https://josipfranjkovic.blogspot.com/2015/04/race-conditions-on-facebook.html)[Awesome Race Condition, ](https://mailinator.blogspot.com/2009/06/beautiful-race-condition.html)[Bitcoin Race Conditions,](https://www.josipfranjkovic.com/blog/race-conditions-on-web)[Dirty Cow, My Favorite,](https://github.com/dirtycow/dirtycow.github.io/wiki/VulnerabilityDetails)[Hyper Threading,](http://gallium.inria.fr/blog/intel-skylake-bug/)[Kernel Race Conditions](https://seclists.org/oss-sec/2013/q1/326)不是 bug ，但仍然很酷--[Random number race generation](https://github.com/dasmithii/RCRand)

## 記憶的東西
[Memory Allocation in Python,](https://lukasa.co.uk/2016/12/Debugging_Your_Operating_System/?hn=1)
[Memory Leaks, ](https://www.joyent.com/blog/walmart-node-js-memory-leak)
[kfree twice to get root](https://seclists.org/oss-sec/2017/q1/471)

## 流程
[Using waitid to escape docker,](https://www.twistlock.com/2017/12/27/escaping-docker-container-using-waitid-cve-2017-5123/)[Famous fork gotcha](http://rachelbythebay.com/w/2014/08/19/fork/)

## 文件系統
[Apple Filesystems, ](https://cxsecurity.com/issue/WLB-2015100149?)
[Ubuntu Filesystems](https://seclists.org/oss-sec/2015/q2/717)

## 事件驅動 IO
[epoll broken](https://idea.popcount.org/2017-02-20-epoll-is-fundamentally-broken-12/)

## 網路
[gethostbyname overflow,](https://www.openwall.com/lists/oss-security/2015/01/27/9)
[ tricking antiviruses,](https://bugs.chromium.org/p/project-zero/issues/detail?id=820)
[Breaking SSL](https://guidovranken.com/2016/02/27/openssl-cve-2016-0799-heap-corruption-via-bio_printf/)

## 排程
[Decades of wasted cores](http://www.ece.ubc.ca/~sasha/papers/eurosys16-final29.pdf)

## 信號
[Privilege Escalation with kill(-1, SIGKILL)](https://www.openwall.com/lists/oss-security/2017/10/12/1)