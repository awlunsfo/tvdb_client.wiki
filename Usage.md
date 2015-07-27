```ruby
require 'tvdb_client'

options = {
  # :username => "biz",                  Optional unless you want access to /user routes
  # :userpass => "baz",                  Optional unless you want access to /user routes
  # :language => "de",                   Set the default language for all requests. Defaults to 'en'
  # :modified_since => "some_GMT_time",  Set the default "If-Modified-Since" header if you want it to persist for all requests
  :apikey   => "my_api_key",
  :host_url => "http://localhost:8080"
}

tvdb = TVDB::Client.new( options )

pokemon = tvdb.series( '76703' )

puts pokemon.data
```