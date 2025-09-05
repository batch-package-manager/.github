# BPM

The **Batch package manager**, is a Package manager for the windows batch “programming language”, with this project you will be able to create *sophisticated* windows batch scripts with a slight level of abstraction, with all the benefits of using dependencies for ease of development.

> [!WARNING] 
> ***BPM is still in the planning and implementation process.***
> 
> Although there is a prototype version, very much in *alpha*, there are no plans close to a stable ecosystem. Soon everything will be documented through the Wiki of the repository or an `DOCUMENTATION.me`, thanks for understanding!

Benefits of BPM:
- Packages: It allows you to build scripts with functionality already abstracted by other packages, you just focus on using those functions!
- Build: You can create a “final” script to perform all the actions you need.
- Hub: With a dedicated place to develop, learn and discover packages and how BPM works, you can create almost* anything you want.
- DX: Focused on super users, IT, DevOps, self-automation, a project to save you from developing everything from scratch, you just install, build... and you're done!

\* ***Don't expect a powershell replacement made only with batch.***

---

## Made for Developers...

The use of the terminal, and therefore batch, in the case of Windows, is one of the most used areas by developers. Starting the server, checking logs, commits, etc. You can do almost anything in your terminal. Although some tasks that require many steps certainly require a simple ``.bat`` to summarize everything to one execution... but let's be honest... building, testing, and maintaining anything non-trivial in Batch can be a painful experience. While some might say Batch is obsolete, its speed and simplicity for task automation are perfect for quick task. The problem isn't the tool, but the lack of a modern ecosystem around it.

**BPM wants to changes that.**

Imagine a world where checking for administrator privileges is as simple as:

```bat
call %util_admin_check%
```

What about being able to parse a JSON config file, colorize your output, or zip a directory, all by importing community-built, secure, and single-purpose packages.
That's BPM. Batch is already fast and ubiquitous. ***Why not make it powerful and elegant too?***

---

## Developer's notice

Although this is a personal project to improve design/devops skills, to be honest, batch is good, but it could be better... I'm not really planning to dedicate 24 hours a day for a scripting language almost completely abandoned, but I do want to develop something useful and functional in order to help developers around the world. So, feel free to create a package to help other developers! :)
