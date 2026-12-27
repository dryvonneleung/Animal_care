# Animal_care

A catalog of free online seminars, recorded talks and short courses on dog and cat health, from pet first aid to end-of-life care.

## View the catalog

Open https://dryvonneleung.github.io/Animal_care/ once GitHub Pages is on, or download `index.html` and open it in a browser. You can browse by topic, search, filter by animal and level, and tick off classes as you finish them.

## Update the catalog

Keep `update_catalog.py` in the same folder as the page. It needs Python 3.9 or later.

```
python update_catalog.py check    # test every link
python update_catalog.py find     # search for new classes, saved to candidates.json
python update_catalog.py apply    # add the classes you approved
```

`find` also needs `pip install anthropic` and an `ANTHROPIC_API_KEY` environment variable, and it makes paid API calls. Never commit your key.

New classes reach the page only after you set `"approve": true` for them in `candidates.json`.

## Please note

These classes are for learning, not for diagnosing or treating animals. If an animal is unwell, contact a vet. Listings and free access can change, so check each provider's page.
