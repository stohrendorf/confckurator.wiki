# The Disaster Scenario

The idea behind _Confckurator_ is to reduce the risk of _Conf\*ckuration_. This easily rememberable word describes
the case of a mis-configuration, which can be the result of different reasons. One of the possible reasons is _manually_
editing configuration files across multiple environments, only changing very few values across the different
environments (e.g., `environment=development` vs. `environment=production`). If such a single variable occurs in
different places in a configuration file, this becomes very error prone. For example, if a database connection specifier depends on the environment, like `database=mysql:production.example.com`, special care must be taken.

Using search-and-replace functionality of your favorite text editor is dangerous, as you can (and probably will) change settings that you didn't want to. If you only use the search functionality and change the settings by hand, you may easily miss a setting. If you have to change several different configurations at once, you can easily forget to touch a
single file. You can now imagine what can happen if you need a special configuration on just a _single_ environment, which is especially often the case for testing environments.

# The Grand Plan

The idea behind this project is to write _configuration templates_ using
[Jinja2 templates](http://jinja.pocoo.org/docs/2.9/), and use the same variable for every place the same value must
be used (like the `environment` mentioned above). Templates themselves don't specify which values are actually placed
there, they're only skeletons without meat. Several of these templates can then be bundled into _packs_, in which you finally assign values to the variables.

If you need to change a setting, you _only_ change it in your pack, and you then have a fully reconfigured pack
available.

## The Lesser Grand Plan

Now, you could use the packs as configurations for a _processing pipeline_. Some pipelines make use of optional steps (and thus optional configurations), while others don't, but they all use the same templates. You can then bundle two
different packs using the same templates, and add another template to the large pipeline pack, and you're done.

### The Tiny Grand Plan

> Pinky: Gee, Brain, what do you want to do tonight?
>
> Brain: The same thing we do every night, Pinky - try to take over the world!
