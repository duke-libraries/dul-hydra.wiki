To install on Mac, with homebrew

```sh
brew install clamav
cd /usr/local/etc
cp freshclam.conf.sample freshclam.conf
```

Edit freshclam.conf

- Comment out `# Example`
- Uncomment `DatabaseMirror db.XY.clamav.net` and change `XY` to `us`
- Save

Run `freshclam -v`

