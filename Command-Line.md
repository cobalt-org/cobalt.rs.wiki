# Command Line

When typing `cobalt -h` you will see following:

```
benny@benny-Lenovo-Y50-70:~/Dev/rust/cobalt/cobalt.rs$ cobalt -h

        cobalt build

Options:
    -s, --source        Source folder, Default: ./
    -d, --destination   Destination folder, Default: ./
    -c, --config        Config file to use, Default: .cobalt.yml
    -l, --layouts       Layout templates folder, Default: _layouts/
    -p, --posts         Posts folder, Default: _posts/
        --debug         Log verbose (debug level) information
        --trace         Log ultra-verbose (trace level) information
        --silent        Suppress all output
    -h, --help          Print this help menu
    -v, --version       Display version
```

As you can see cobalt has some defaults on which it relies. You still can change these defaults through the [config](https://github.com/cobalt-org/cobalt.rs/wiki/Config-File) file or when passing in proper arguments for `cobalt build`.

## Examples:

My source folder lives under `/home/my_user/my_blog` and the build should live under `/home/my_user/builded_blog`.

No problem just use the build command with that flags and options:

```
cobalt build --source /home/my_user/my_blog --destination /home/my_user/builded_blog
```

----------------------------------------------------------------------------------------------------------

I want to use another folder for layouts and posts.

Per default it will try to use layout files which you extend from in `_layouts/` and posts in `_posts/`

```
cobalt build --layouts /home/my_user/my_blog/my_custom_layout_folder --posts /home/my_user/my_blog/my_custom_post_folder
```