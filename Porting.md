Porting requires a lot of work for very little gain. For example, [here is the difference between 1.20.1 and 1.21.1 for a single mod](https://github.com/Luke100000/ImmersiveAircraft/compare/1.20.1...1.21.1?diff=unified&w=). There are hundreds of changed files and thousands of lines of code—just the port, with no new features, and it is probably even more buggy than before.

Porting takes time, and fixing all the bugs caused by the changes takes even more time. This effort increases with the number of versions that must be maintained simultaneously. Wouldn't it make more sense to focus on creating more or better content instead? Therefore, it is reasonable to collectively agree on "modding versions" such as 1.18.2, 1.19.2, and 1.20.1.

To understand the scale: if every mod had to update to every patch, and a single version port takes around 1 hour (which is a gross underestimation), and considering there are currently over 100,000 Minecraft mods, every patch would waste over 100,000 working hours! That is equivalent to 50 people working full time for an entire year. That is enough workforce to create Minecraft 2, every single patch! And for what? A funny retexture of spawn eggs? (I'm looking at you, 1.21.5!)

For everyone's sanity and to ensure that as many mods as possible run on the same version, the following versions are currently supported by me and most other modders:

| Version | 1.16.5 | 1.18.2 | 1.19.2 | 1.20.1 | 1.21.1 | 26.1.2 | 26.2 |
|---------|--------|--------|--------|--------|--------|--------|------|
| Status  | LTS    | LTS    | LTS    | Active | Dev    | Port   | Port |

* **LTS** will only receive very crucial bug fixes.
* **Active** is the recommended version which receives fixes and features, but no new mods. Use it for a stable modding experience.
* **Dev** receives new mods or larger feature updates which makes backporting too painful.
* **Port** means it is a version currently being ported, and it may be replaced by another version at any time. I do not recommend using the newest major version for modding.

For guidance on what version have traction and should be picked, check out https://rinthex.conczin.net/versions


## For Developers

I'm always happy to receive help, but please sync first before porting anything because:

* I port features forward only, starting from the lowest supported branch. For example, if 1.20.1 is supported, I add fixes/features there first, then propagate them upwards to 1.21.1, etc. If a feature is added directly to 1.21.1, it either forces dropping 1.20.1 into LTS or creates an annoying, conflict-heavy backport.
* I will not port or accept ports to irrelevant versions. About 40% of the work is the port itself; the other 60% is testing and maintenance, which would fall back on me.
* Do not mix ports with feature/bugfix PRs.


## For Issues Reporter

* Please do not open GitHub issues for port requests. This is not an issue, nor does it affect when and if I port.