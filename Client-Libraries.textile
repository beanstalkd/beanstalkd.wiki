Feel free to add to this list.

 * Common Lisp: "cl-beanstalk":http://github.com/antifuchs/cl-beanstalk
 * Erlang: "erlang-beanstalk":http://github.com/tim/erlang-beanstalk
 * Go: "beanstalk.go":http://github.com/kr/beanstalk.go
 * Haskell: "hbeanstalk":http://github.com/scsibug/hbeanstalk
 * Io: "beanstalk-client-io":http://github.com/iamaleksey/beanstalk-client-io/
 * Java: "JavaBeanstalkClient":http://github.com/RTykulsker/JavaBeanstalkClient/
 * Node.js: "nodestalker":http://github.com/pascalopitz/nodestalker
 * Node.js: "beanstalk.js":http://github.com/fictorial/beanstalk.js
 * OCaml: "beanstalk-client-ocaml":http://github.com/dustin/beanstalk-client-ocaml
 * Perl: "Beanstalk::Client":http://search.cpan.org/dist/Beanstalk-Client/
 * Perl: "Queue::Beanstalk":http://search.cpan.org/dist/Queue-Beanstalk/
 * PHP: "pheanstalk":http://github.com/pda/pheanstalk/
 * PHP: "beanstalk":http://sourceforge.net/projects/beanstalk/
 * Python: "pybeanstalk":http://code.google.com/p/pybeanstalk/
 * Python: "beanstalkc":http://github.com/earl/beanstalkc/ - and a "Django wrapper":http://github.com/jonasvp/django-beanstalkd/
 * Rails: "async-observer":http://async-observer.rubyforge.org/
 * Ruby: "beanstalk-client-ruby":http://beanstalk.rubyforge.org/ &mdash; to install, type @gem install beanstalk-client@
 * Ruby EventMachine: "em-jack":http://github.com/dj2/em-jack
 * Scheme: "beanscheme":http://github.com/ocorcoll/beanscheme
 * .NET/C#: "beanstalk-sharp":http://github.com/jtdowney/beanstalk-sharp

h2. Others

Make your own client API. It's easy! The "1.3 protocol doc":http://github.com/kr/beanstalkd/tree/v1.3/doc/protocol.txt?raw=true gives a complete description of the beanstalk protocol.

*Note:* as of version 1.0 the protocol will remain compatible until beanstalkd 2.0. Any client written to work with a 1.x beanstalkd will also work, unchanged, with any later beanstalkd before 2.0.

You can find the bleeding-edge latest "protocol.txt in git":http://github.com/kr/beanstalkd/tree/master/doc/protocol.txt.
