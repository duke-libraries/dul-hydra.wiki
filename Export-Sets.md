## Dependencies

* mime-types
* paperclip
* rubyzip

## Initialization

Run `bundle install`

Run `rake db:migrate` and `rake db:test:prepare`

Create `config/initializers/paperclip_defaults.rb` as below:

```ruby
Paperclip::Attachment.default_options.update({
  :hash_secret => "SOME_RANDOM_SECRET"
})
```

Replace `"SOME_RANDOM_SECRET"` with hash generated from Rails console

```
> SecureRandom.urlsafe_base64(64)
 => "iyIfvTY0Qt5qCTcSiNVMfLVFebqCrlRBNvm4hgBKeHMkHipYozKcmlOx2DIweSqtGLT362Wa_IDRHzcLE3G6_A" 
```

If using irb instead of Rails console, execute `require 'securerandom'` first.