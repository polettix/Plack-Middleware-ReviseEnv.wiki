If you have been using [Dancer::Middleware::Rebase][dmr-github] ([also on CPAN][dmr-cpan]), you might have been hit by the fact that the module is actually just a [Plack][] middleware actually. When that module was done, though, it was targeting [Dancer][] and was tested as such, so I didn't feel comfortable in putting it into the wider [Plack::Middleware][] namespace.

This [didn't go unnoticed](https://github.com/polettix/Dancer-Middleware-Rebase/issues/1#issue-110931603) and, by the way, this is why I love the Perl community.

If you look inside the box, the middleware does very little:

- overrides `psgi.url_scheme`, `HTTP_HOST` and `SCRIPT_NAME` in `$env` before it arrives to the application down the road;
- optionally strips the initial part of `PATH_INFO` too, although this is actually less needed as it's easy to avoid needing this (it eventually boils down on avoiding putting the prefix in the reverse proxy itself, so nothing fancy actually).

The first part can be easily addressed with `Plack::Middleware::ReviseEnv`. For example, the following configuration:

    plack_middlewares:
      -
         - "+Dancer::Middleware::Rebase"
         - base
         - "http://example.com:8080/path/to/app"

can be turned into this:

    plack_middlewares:
      -
         - ReviseEnv
         - revisors
         -
           psgi.url_scheme: "http"
           HTTP_HOST:       "example.com:8080"
           SCRIPT_NAME:     "/path/to/app"

This is, admittedly, more verbose and lower level. So where's the advantage?

One thing you can do with `Plack::Middleware::ReviseEnv` is to take values from the environment instead of hardwiring them in the configuration file. So you can write this instead:

    plack_middlewares:
      -
         - ReviseEnv
         - revisors
         -
           psgi.url_scheme: "[% MYAPP_SCHEME %]"
           HTTP_HOST:       "[% MYAPP_HOST_PORT %]"
           SCRIPT_NAME:     "[% MYAPP_PATH %]"

and define environment variables `MYAPP_SCHEME`, `MYAPP_HOST_PORT` and `MYAPP_PATH`.

This comes very handy if you are playing with deployment environment that might add additional levels of nesting (e.g. containers via [Docker][]), as it allows you to move a few configurations out of the application configuration file into the more generic environment definition. For example, if your application is deployed via [docker-compose][], you might end up with something like this:

    version: "2"
    services:
   
       nginx:
          depends_on:
             - the-service
          ports:   ['8080:80']
          ...
    
       the-service:
          env:
             MYAPP_SCHEME:    https
             MYAPP_HOST_PORT: www.example.com:8080
             MYAPP_PATH:      /path/to/app
          ...

Note that we're adding a remapping from port 8080 in the host to port 80 in the container where [nginx][] is running, so it's like there is an additional layer of transparent reverse-proxying that [nginx][] is not aware of. This is why I like being now able to define the rebasing parameters in the environment!

[dmr-github]: https://github.com/polettix/Dancer-Middleware-Rebase
[dmr-cpan]: https://metacpan.org/pod/Dancer::Middleware::Rebase
[Plack]: https://metacpan.org/pod/Plack
[Dancer]: https://metacpan.org/pod/Dancer
[Plack::Middleware]: https://metacpan.org/pod/Plack::Middleware
[Docker]: https://www.docker.com/
[docker-compose]: https://docs.docker.com/compose/
[nginx]: http://nginx.org/