There are currently 6 setting found in
`plugins/GeneticChickengineering/config.yml`:

Setting | Value Type | Default Value | Description
------- | ---------- | ------------- | -----------
`auto-update` | boolean | true | Should the plugin check for updates on startup
`display-resource-in-name` | boolean | true | Should custom names be used to show resources
`max-mutation` | int | 2 | The max number of heterozygous genes a newly converted chicken can generate, from 1-6
`mutation-rate` | int | 50 | The percent chance that a newly converted chicken will have any recessive alleles, from 1-100
`resource-fail-rate` | int | 0 | The percent chance that a chicken will produce an egg instead of a resource, from 0-100
`resource-base-time` | int | 14 | The base time for resource generation, from 14-100
`commands.enabled` | boolean | true | Should commands be enabled globally
`commands.____.enabled` | boolean | true | Should this specific command be enabled
`commands.____.permission` | string | `geneticchickengineering.commands.____` | What permission is needed to execute this command
`enable-pain` | boolean | false | Should the [pain](https://github.com/kii-chan-reloaded/GeneticChickengineering/wiki/Pain) system be utilized
`pain-chance` | double | 2 | Percent chance per half second that a chicken in an active machine should be inflicted pain
`pain-kills` | boolean | false | Should machines be able to reduce a chicken's health to 0, killing it
`heal-rate` | int | 2 | The time it should take the Restoration Chamber to restore 0.25 of a chicken's health
`allow-nether-water` | boolean | false | Should Water Eggs be able to be used in Nether environments

For an easier GCE experience, raise one or both of `max-mutation` and
`mutation-rate`. For more of a challenge, lower one or both of `max-mutation`
and `mutation-rate`, raise one or both of `resource-fail-rate` and
`resource-base-time`, and/or enable [Pain](https://github.com/kii-chan-reloaded/GeneticChickengineering/wiki/Pain).

## Permissions

There are currently 2 permissions created by GCE:

Permission | Default | Detail
---------- | ------- | ------
`geneticchickengineering.commands.makechicken` | OP | Players with this permission can execute the `MakeChicken` command
`geneticchickengineering.commands.calculatechance` | true | Players with this permission can execute the `CalculateChance` command
