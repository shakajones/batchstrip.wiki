MKVToolNix comes with a GUI as part of the official install package. Individual file operations can be completed through this GUI. However, we are interested in providing batch processing of files, and in the words of the developer:

> Sorry, but such a feature will never be implemented in MKVToolNix GUI itself.

The documentation instead provides (helpful examples of scripting shell commands in Ruby)[https://gitlab.com/mbunkus/mkvtoolnix/-/wikis/Automation-examples]). The below example demonstrates how a simple library can be created for interacting with the CLI interface, and thus can be used as a basis for our batch processes.

```
#!/usr/bin/env ruby

# version 2019-01-24-01

require "json"
require "tempfile"

def identify_file file_name
  Tempfile.create(["mkvmerge-arguments", ".json"], nil, :encoding => "utf-8") do |file|
    file.puts JSON.dump([ "--identification-format", "json", "--identify", file_name ])
    file.close

    return JSON.load(`mkvmerge @#{file.path}`)
  end
end

def multiplex_file arguments
  Tempfile.create(["mkvmerge-arguments", ".json"], nil, :encoding => "utf-8") do |file|
    file.puts JSON.dump(arguments)
    file.close

    system "mkvmerge @#{file.path}"
  end
end

def edit_file_properties arguments
  Tempfile.create(["mkvpropedit-arguments", ".json"], nil, :encoding => "utf-8") do |file|
    file.puts JSON.dump(arguments)
    file.close

    system "mkvpropedit @#{file.path}"
  end
end

```

Under the hood, MKVToolNix is written primarily in C++, with some Ruby. Benchmarking could be interesting, but it seems safe to say that a single instance should be reasonably performant. And if not, somebody's going to have to learn some C++. Choice of backend language (see [issue #4](https://github.com/shakajones/groupstrip/issues/4)) will likely determine any further performance bottlenecks. 

Regardless of the backend language chosen, the most obvious action loop would appear to be:
1. run mkvextract to pull desired files from target .mkv
2. run mkvmerge to create new .mkv with desired files and flags (i.e. default subtitles)

This poses the question of whether parallelism is necessary or even desirable. If batch extraction and batch merging run concurrently, then a given mkvmerge can await the results of its associated mkvextract before resolving. If these processes run in parallel, then we would be awaiting the results from each extraction anyway. So really, what we are looking for at a low level is concurrency, as opposed to parallelism.

However, this does not preclude us from using parallelism for running *multiple* batch processes. For example, optimizing a season of Baki while simultaneously. optimizing a season of Gilmore Girls. I wouldn't consider this functionality to be part of MVP, but it's worth considering as stretch goal.