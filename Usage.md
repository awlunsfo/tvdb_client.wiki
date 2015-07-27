```ruby
require 'tvdb_client'
require 'pp'
require 'benchmark'

now = Time.now.strftime( "%a, %e %b %Y %H:%M:%S" ) + " GMT"

options = {
  # :username => "biz",         Optional unless you want access to /user routes
  # :userpass => "baz",         Optional unless you want access to /user routes
  :apikey   => "my_api_key",
  # :language => "de",          Set the default language for all requests. Defaults to 'en'
  # :modified_since => now,     Set the default "If-Modified-Since" header if you want it to persist for all requests
  :host_url => "http://localhost:8080"
}

tvdb = TVDB::Client.new( options )

pokemon = tvdb.series( '76703' )

puts pokemon.data
```