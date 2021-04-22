## Configuration Options
You're allowed the opportunity to further configure TenorJS to your liking when loading and readying the library. You will find below a list of the available client configuration options as well as other resources and references from the official Tenor API documentation.

Here is a full list of the available client configuration options:

| # | Parameter | Description | Default Value | Options
--- | --- | --- | --- | ---
1 | key | The Tenor API developer key. | n/a | Get one [here](https://tenor.com/developer/keyregistration).
2 | filter | The content safety filter level. | off | off / low / medium / high
3 | locale | The default language to interpret the search string. | en_US | ISO 639-1 language code / 2-letter ISO 3166-1 country code
4 | media | Reduce the number of GIF formats returned. | minimal | minimal (tinygif, gif, mp4) / basic (nanomp4, tinygif, tinymp4, gif, mp4, nanogif)
5 | date_format | The default date format. | D/MM/YYYY - H:mm:ss A | Left to the developers' discretion.
6 | ratio_range | Filter the GIFs list to only include items with aspect ratios that fit the selected range. | all | all (no constraints) / wide (0.42 <= aspect ratio <= 2.36) / standard (.56 <= aspect ratio <= 1.78)