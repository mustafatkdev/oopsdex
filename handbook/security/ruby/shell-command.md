---
title: A Ruby variable is put into a system command
files:
  - '*.rb'
  - '*.rake'
match:
  - '(^|[^.\w]|Kernel\.|Process\.)(system|exec|spawn)[( ]\s*"[^"]*#\{[^"]*"\s*(\)|$|,\s*\w+:|&&|\|\||if\b|unless\b|or\b|and\b)'
  - '\b(IO\.popen|Open3\.\w+)[( ]\s*"[^"]*#\{[^"]*"\s*(\)|$|,\s*\w+:|do\b|\{)'
  - '(^|[=(,]|return|puts)\s*`(git|ping|curl|wget|convert|magick|ffmpeg|docker|tar|zip|unzip|cat|grep|find|openssl|identify|pdftotext) [^`]*#\{'
except: 'Shellwords|shellescape'
unsafe:
  - 'system("ping -c 1 #{host}")'
  - 'system "convert #{path} out.png" or raise "failed"'
  - 'out, status = Open3.capture2e("ping -c 1 #{host}")'
  - 'result = `ping -c 1 #{host}`'
safe:
  - 'system("ping", "-c", "1", host)'
  - 'system("convert", "#{name}.jpg", "#{name}.png")'
  - 'out, status = Open3.capture2e("ping", "-c", "1", host)'
  - 'result = `ping -c 1 #{Shellwords.escape(host)}`'
links:
  - https://guides.rubyonrails.org/security.html#command-line-injection
  - https://docs.ruby-lang.org/en/master/Open3.html
---

## Risk
With one text, Ruby can start a shell. If the variable comes from a visitor, they can add
their own command, like `example.com; rm -rf .`, and it runs on your server.

## Fix
1. Pass each part as its own text. There is no shell then:
   `system("ping", "-c", "1", host)`
2. If you need the output, use `Open3` and not backticks:
   ```ruby
   require "open3"

   output, status = Open3.capture2e("ping", "-c", "1", host)
   ```
3. A value that starts with `-` can still be read as an option. Check it first, for
   example with a list of allowed values.
4. If you really need a shell, wrap every variable: `Shellwords.escape(host)`
