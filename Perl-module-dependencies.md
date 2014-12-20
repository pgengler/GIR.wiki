This is a list of the Perl modules that are required by the bot.

# Required for core bot
* DBI and DBD::Pg (Ubuntu package: libdbd-pg-perl)
* File::Copy
* File::Spec
* Getopt::Long
* Net::IRC (Ubuntu package: libnet-irc-perl)
* POSIX
* Symbol
* Text::Wrap
* Thread::Pool::Simple (Ubuntu package: libthread-pool-simple-perl)
* YAML (Ubuntu package: libyaml-perl)

# Required by modules
* Encode (used by: Translate)
* Graph (used by: Convert; Ubuntu package: libgraph-perl)
* HTML::TreeBuilder::XPath (used by: StockQuote; Ubuntu package: libhtml-treebuilder-xpath-perl)
* HTTP::Entities (used by: Bash, ExchangeRates, QDB; Ubuntu package: libhtml-parser-perl)
* HTTP::Request (used by: ExchangeRates, ShortenURL, StockQuote, Translate)
* JSON (used by: ShortenURL; Ubuntu package: libjson-perl)
* LWP::Simple (used by: Oil, Weather)
* LWP::UserAgent (used by: Aviation, Bash, ExchangeRates, QDB, ShortenURL, StockQuote, Translate; Ubuntu package: libwww-perl)
* Socket (used by: DNS)
* URI::Escape (used by: ShortenURL, Translate)
* XML::Simple (used by: ExchangeRates, Translate, Weather; Ubuntu package: libxml-simple-perl)

# Optional
* Acme::Time::Asparagus (to enable 'veggietime' in Time module)
* Time::Beat (to enable 'swatch' in Time module)