# Muru3d

3D modeling

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'muru3d'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install muru3d

## Usage

    $ bundle exec muru3d

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/meringu/muru3d.

## Building on a current compiler

The `opengl` and `glu` gems predate GCC 14, which rejects their C code. Install them with a compiler that has
`-std=gnu11 -Wno-int-conversion -Wno-incompatible-pointer-types` added.
