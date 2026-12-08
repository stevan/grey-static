# grey::static

grey::static is a module loader for Perl 5.42. A program names the
features it wants in one `use` line and gets their classes, which are
written with Perl's `class` feature:

```perl
use v5.42;
use grey::static qw[ functional stream ];
```

## How it was built

grey::static brings together several earlier projects of mine. Most of
it is code I wrote by hand in those projects, among them:

- the streams (`stream`), from [p5-Stream](https://github.com/stevan/p5-Stream);
- the actors (`concurrency::actor`), from [Yakt](https://github.com/stevan/Yakt),
  which followed [Acktor](https://github.com/stevan/Acktor) and
  [Stella](https://github.com/stevan/Stella); some tests and changes
  were added later with Claude;
- the metaobject protocol (`mop`), from [p5-B-Stream](https://github.com/stevan/p5-B-Stream);
- `Tensor`, `Matrix` and `Scalar` (`datatypes::numeric`), from
  [p5-matrix-utils](https://github.com/stevan/p5-matrix-utils), whose
  core I wrote by hand and later extended with Claude.

The `error` and `source` features were written by Claude Code, which
also helped me put the pieces together, organise them and document
them.

## Features

- `error`: errors that print the source around where they were thrown,
  with a hint and a stack trace (`Error`)
- `functional`: `Function`, `BiFunction`, `Predicate`, `Consumer`,
  `BiConsumer`, `Supplier` and `Comparator`
- `stream`: lazy, pull-based streams (`Stream`)
- `io::stream`: lines of a file, and the files in a directory, as
  streams (`IO::Stream::Files`, `IO::Stream::Directories`)
- `time::stream`: epoch, monotonic and delta time as streams (`Time`)
- `concurrency::reactive`: push-based streams with backpressure (`Flow`)
- `concurrency::util`: an event-loop `Executor`, a `ScheduledExecutor`
  that runs callbacks after delays in milliseconds, and `Promise`
- `concurrency::actor`: actors with mailboxes, signals and supervisors
  (`ActorSystem`, `Actor`)
- `datatypes::numeric`: `Tensor`, `Scalar`, `Vector` and `Matrix`
- `datatypes::collections`: immutable `List`, `Stack`, `Queue`, `Set`
  and `Map`
- `datatypes::util`: `Option` and `Result`, with `Some`, `None`, `Ok`
  and `Error` to make them
- `tty::ansi`: terminal colours, cursor, screen and mouse (`ANSI`)
- `mop`: a package's symbols, and its namespace or method resolution
  order, as streams (`MOP`)
- `logging`: `LOG`, `INFO`, `DIV`, `OPEN`, `TICK` and `CLOSE`

`source` is loaded every time: it keeps the source of each file that
uses grey::static, so that `error` can show it.

## Requirements

- Perl 5.42
- Path::Tiny (for `io::stream`), Term::ReadKey (for `tty::ansi`) and
  Time::HiRes
- for the tests, Test::More, Test::Differences and Test::Exception

## Installation

```bash
perl Makefile.PL
make
make test
make install
```

## Some of it in use

Errors show where they came from:

```perl
use v5.42;
use grey::static qw[ error ];

my $id = -1;
Error->throw(
    message => "Invalid user ID: $id",
    hint    => "User IDs must be positive integers"
) if $id < 1;
```

```
error: Invalid user ID: -1 (hint: User IDs must be positive integers)
    ╭─[example.pl:5]
 3 │
 4 │my $id = -1;
 5 │Error->throw(
   │╰──────────── error occurred here
 6 │    message => "Invalid user ID: $id",
 7 │    hint    => "User IDs must be positive integers"
   ╰
```

followed by a stack trace.

Streams are lazy, so an infinite one is fine as long as something stops
it (`iterate` does not emit its seed):

```perl
use v5.42;
use grey::static qw[ functional stream ];

my @evens = Stream->iterate(0, sub ($x) { $x + 1 })
    ->grep(sub ($x) { $x % 2 == 0 })
    ->take(5)
    ->collect(Stream::Collectors->ToList);

say "@evens";    # 2 4 6 8 10
```

Files and directories as streams:

```perl
use v5.42;
use grey::static qw[ functional stream io::stream ];

my @errors = IO::Stream::Files->lines('access.log')
    ->grep(sub ($line) { $line =~ /ERROR/ })
    ->collect(Stream::Collectors->ToList);

my @files = IO::Stream::Directories->walk('.')
    ->grep(sub ($path) { $path->is_file })
    ->collect(Stream::Collectors->ToList);
```

A `Flow` pushes values through its operations as they are submitted:

```perl
use v5.42;
use grey::static qw[ functional concurrency::reactive ];

my $pub = Flow::Publisher->new;

Flow->from($pub)
    ->map(sub ($x) { $x * 2 })
    ->filter(sub ($x) { $x > 5 })
    ->to(sub ($x) { say "Got: $x" })
    ->build;

$pub->submit($_) for 1 .. 5;
$pub->close;    # Got: 6, Got: 8, Got: 10
```

Promises run on an executor:

```perl
use v5.42;
use grey::static qw[ concurrency::util ];

my $executor = Executor->new;
my $promise  = Promise->new(executor => $executor);

$promise
    ->then(sub ($x) { $x * 2 })
    ->then(
        sub ($x) { say "Result: $x" },
        sub ($e) { say "Error: $e" }
    );

$promise->resolve(21);
$executor->run;    # Result: 42
```

An actor:

```perl
use v5.42;
use experimental qw[ class ];
use grey::static qw[ concurrency::util concurrency::actor ];

class Greet :isa(Actor::Message) {
    field $name :param :reader;
}

class Greeter :isa(Actor) {
    method receive ($ctx, $msg) {
        if ($msg isa Greet) {
            say "Hello, " . $msg->name . "!";
            $ctx->stop;
            return true;
        }
        return false;
    }
}

ActorSystem->new->init(sub ($ctx) {
    my $greeter = $ctx->spawn(Actor::Props->new( class => 'Greeter' ));
    $greeter->send(Greet->new( name => 'World' ));
})->loop_until_done;    # Hello, World!
```

Vectors and matrices:

```perl
use v5.42;
use grey::static qw[ datatypes::numeric ];

my $v1 = Vector->new(shape => [3], data => [1, 2, 3]);
my $v2 = Vector->new(shape => [3], data => [4, 5, 6]);

say $v1->add($v2);              # <5 7 9>
say $v1->dot_product($v2);      # 32

my $m = Matrix->new(shape => [2, 2], data => [1, 2, 3, 4]);
say $m->matrix_multiply($m->transpose);
```

Immutable collections, and `Option`:

```perl
use v5.42;
use grey::static qw[ functional datatypes::collections datatypes::util ];

my $list = List->of(1, 2, 3, 4, 5);
say $list->map(Function->new(f => sub ($x) { $x * 2 }));    # List[2, 4, 6, 8, 10]

my ($top, $rest) = Stack->of(1, 2, 3)->pop->@*;
say "$top $rest";                                           # 3 Stack[1, 2]

say Set->of(1, 2)->union(Set->of(2, 3));                    # Set{1, 2, 3}

my $map = Map->of(name => 'Alice', age => 30);
say $map->get('name')->get;                                 # Alice
say None()->get_or_else('nobody');                          # nobody
```

## Examples

`examples/` has longer programs:

- `actor/`: hello world, ping-pong, and an actor that uses timers
- `cek-lisp/`: a small Lisp on a CEK machine, with call/cc
- `concurrency-integration/`: streams, flows and promises together
- `errors/`: what `error` prints
- `events/`: an event pipeline built on `Flow`, with tests
- `logstats/`: log analysis with streams, with tests and sample logs

## Tests

```bash
prove -lr t/
prove -lv t/grey/static/02-stream/001-basic.t
```

Three test files that time `ScheduledExecutor` fail at present. It
truncates each timer's end time to the millisecond, so a timer can fire
up to a millisecond early, and the tests check that the whole delay has
passed.

## Documentation

Each feature has POD (`perldoc grey::static`, `perldoc
grey::static::stream`, and so on). `docs/` has longer guides to the
collections, `Flow`'s operations and the actors.

## Limitations

- It is single-threaded, and was not written for threads.
- `ScheduledExecutor` waits in real time.
- `source` keeps up to 100 files (`$grey::static::source::MAX_CACHE_SIZE`).

## Licence

Copyright (c) 2025 Stevan Little. Released under the same terms as
Perl itself: the Artistic License, or the GNU General Public License,
version 1 or later. The text is in [`LICENSE`](LICENSE).
