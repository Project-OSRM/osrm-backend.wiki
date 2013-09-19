There's a [osrm cookbook](http://community.opscode.com/cookbooks/osrm) maintained by [chr4](https://github.com/chr4) that you can use to deploy osrm-routed as well as download, prepare and extract OSRM maps.

For example, to download, extract and prepare the OSRM map for Europe, use this in your recipe:

```ruby
include_recipe 'osrm::install_git'

osrm_map 'europe' do
  action :create_if_missing
end
```

And spawn up routed

```ruby
osrm_routed 'europe' do
  user   'osrm-routed'
  listen '0.0.0.0'
  port   5000
end
```

Have a look at the [cookbooks readme](https://github.com/chr4-cookbooks/osrm) for more details. 