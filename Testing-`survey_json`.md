# Testing `survey_json`

To test `survey_json` on the frontend, you will need to do a few things first.

1. Make sure you have registered
1. Make sure you are logged in
1. Get your user `id` value from rethinkdb ([instructions](https://github.com/SFII/scq/wiki/Testing-%60survey_json%60#getting-your-user-id-from-rethinkdb))
1. Put your user `id` value into the `bootstrap_data()` method in `server.py`
1. Run `make bootstrap_data`
1. Watch as glorious, glorious surveys percolate into your dashboard.

## Getting your user `id` from rethinkdb

1. go to `http://localhost:8080/#dataexplorer`
1. Enter a new query: `r.db('scq').table('User')`
1. Find the key labeled `id`, and copy the value