## To install on Mac, with homebrew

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

## Ruby

Install `clamav` gem

Scan file:

```ruby
ClamAV.instance.scanfile(path)
```

Returns virusname (String), if found, or exit code (Fixnum, 0 is success)

Info:

```ruby
# ClamAV version
ClamAV.instance.version
```

```sh
# ClamAV version/DB version
sigtool --version
```