# Basic Series Information

```ruby
require 'tvdb_client'
require 'pp'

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

puts pokemon

# #<TVDB::Series:0x007ffee91d5430>

pp pokemon.data

# {"data"=>
#   {"id"=>76703,
#    "seriesName"=>"Pokémon",
#    "aliases"=>
#     ["Pokemon",
#      "Diamond and Pearl",
#      "Pocket Monsters",
#      "Pokémon: Black & White"
#     ],
#    "banner"=>"graphical/76703-g6.jpg",
#    "seriesId"=>"467",
#    "status"=>"Continuing",
#    "firstAired"=>"1997-04-01",
#    "network"=>"TV Tokyo",
#    "networkId"=>"",
#    "runtime"=>"30",
#    "genre"=>["Animation", "Children"],
#    "actors"=>
#     ["Adam Blaustein",
#      "Ted Lewis",
#      ...
#     ],
#    "overview"=>
#     " A young boy named Ash Ketchum embarks on a journey to become a \"Pokemon Master\"...",
#    "lastUpdated"=>1437155768,
#    "airsDayOfWeek"=>"",
#    "airsTime"=>"",
#    "rating"=>"TV-Y",
#    "imdbId"=>"tt0176385",
#    "zap2itId"=>"",
#    "added"=>"",
#    "addedBy"=>nil
#  }
# }

# See below for more details on the following use cases
## Episodes

pokemon.episodes.list                              # paginated list of all episodes for the series
pokemon.episodes( language: "fi" ).list            # overwrite the default language
pokemon.episodes( page: 2 ).list                   # specify what page to return
pokemon.episodes.query( airedSeason: 15 )          # get all episodes in season 15
pokemon.episodes.query_params                      # return a list of valid query params

## Images
pokemon.images.list                                # summary of all images for the series
pokemon.images.query( keyType: "fanart" )          # query for series images
pokemon.images.query_params                        # return a list of valid query params

## Filtering
pokemon.filter( keys: "seriesName,aliases" ).list  # filter the series record by the given keys
pokemon.filter.params                              # list of keys to filter by
```

# Episodes

## Getting the list of episodes for a series

```ruby
pokemon.episodes.list

# {
#  "errors"=>nil,
#  "links"=>{"first"=>1, "last"=>10, "next"=>2, "prev"=>nil},
#  "data"=>
#   [{"absoluteNumber"=>"1",
#     "airedEpisodeNumber"=>1,
#     "airedSeason"=>"1",
#     "dvdEpisodeNumber"=>nil,
#     "dvdSeason"=>nil,
#     "episodeName"=>"Pokémon! I Choose You!",
#     "firstAired"=>"1997-04-01",
#     "id"=>208318,
#     "language"=>{"episodeName"=>"en", "overview"=>"en"},
#     "overview"=>
#      "After beginning his Pokémon journey, Ash is supposed to meet Professor Oak.."},
#    {"absoluteNumber"=>"83",
#     "airedEpisodeNumber"=>1,
#     "airedSeason"=>"2",
#     "dvdEpisodeNumber"=>nil,
#     "dvdSeason"=>nil,
#     "episodeName"=>"Pallet Party Panic",
#     "firstAired"=>"1999-12-04",
#     "id"=>208400,
#     "language"=>{"episodeName"=>"en", "overview"=>"en"},
#     "overview"=>
#      "Following the completion of the Pokémon League, Ash is back home..."}
#      ...
#   ]
# }
}
```

You may also specify the page by passing in a `page` parameter

```ruby
pokemon.episodes( page: 2 ).list

#{
# "errors"=>nil,
# "links"=>{"first"=>1, "last"=>10, "next"=>3, "prev"=>1},
# "data"=>
# ...
```

## Query episodes on a series

```ruby
pokemon.episodes.query( airedSeason: 15 )

# {
#  "errors"=>nil,
#  "links"=>{"first"=>1, "last"=>1, "next"=>nil, "prev"=>nil},
#  "data"=>
#   [{"absoluteNumber"=>"744",
#     "airedEpisodeNumber"=>1,
#     "airedSeason"=>"15",
#     "dvdEpisodeNumber"=>nil,
#     "dvdSeason"=>nil,
#     "episodeName"=>"All for the Love of Meloetta!",
#     "firstAired"=>"2012-06-21",
#     "id"=>4330906,
#     "language"=>{"episodeName"=>"en", "overview"=>"en"},
#     "overview"=>
#      "After winning his eighth gym badge, Ash..."},
#   ....
# }
```
