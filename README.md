# Weekly spending

A counter that starts at a set amount every Monday (Winnipeg time), $600 unless you change it, and drops as you log spending.
To log something, type the amount and tap a category. The pencil adds a note or an earlier day.
Tap a logged purchase to change its note. Search finds notes and categories across every week.
It is one HTML file with no dependencies and no build step, and it works offline.

## Where the data is

Spending is stored only in the browser on your phone. It is never sent to GitHub or anywhere else,
so the site can be public: anyone else who opens it sees an empty counter of their own.

That also means a lost phone or cleared site data loses the numbers. Use **Settings > Back up**
to save a file to Drive, and **Restore** to load it again. Don't commit backup files to this repo.

## Host it on GitHub Pages

1. Put these files in the root of a repository's `main` branch.
2. In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open the address it shows in Chrome on your phone, then **menu > Add to home screen > Install**.

## Change it

The default budget, categories and UTC offset are constants at the top of the script in `index.html`.
The starting amount can also be changed in the app, under **Settings**.
