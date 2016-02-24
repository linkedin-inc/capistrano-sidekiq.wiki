# Improve JRuby detection

1. Detect whether we're using JRuby on remote machines instead of local.
2. Also detect JRuby when generating monit script.

PR: https://github.com/seuros/capistrano-sidekiq/pull/145

# Try kill -9 existing sidekiq

Sometimes sidekiq won't quit normally, donno if this can fix it.