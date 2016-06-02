Hi, thanks for your interest in contributing to the Falcon framework! 

Falcon is a very fast, very *minimal* Python web framework for creating microservices, app backends, and higher-level frameworks. Rather than attempting to pave over the web, Falcon embraces HTTP and the REST architectural style.

We invite everyone to come hack with us on the framework or your own Falcon-related project. This is a great opportunity to learn about web internals and Python performance tuning. First-time contributors of all skill levels are welcome. During this year's sprint we'll be working on the [1.1 milestone](https://github.com/falconry/falcon/milestones/Version%201.1).

Already using Falcon? Please add your project or organization to [Who's Using Falcon](https://github.com/falconry/falcon/wiki/Who's-Using-Falcon%3F). If you've developed an add-on, please include it in the [Add-on Catalog](https://github.com/falconry/falcon/wiki/Add-on-Catalog). Thanks!

Hope to see you there!

@kgriffs

## Useful Links:

* [Falcon Home](http://falconframework.org/)
* [Falcon 1.1 Milestone @ GitHub](https://github.com/falconry/falcon/milestones/Version%201.1)
* [Falcon Contributor's Guide](https://github.com/falconry/falcon/blob/master/CONTRIBUTING.md)

## IRC:

**#falconframework** on Freenode

## Major Features

* **Native Twisted support.** Tulip is promising, and we'll get there as well, but we are starting with Twisted since it is currently the most battle-tested, production-grade approach to async workloads within the Python ecosystem.
* **Filter support for URI templates.** The idea here is to allow a URI template to include some kind of transformation filter for a given parameter. For example, specifying `int` would result in the param being parsed as an int. This could also be used for input validation.
* **Form support**. We need to make sure Falcon has fast, first-class support for parsing `multipart/form-data` and `application/x-www-form-urlencoded`. If we do this as an add-on, we'll probably still need to do some work on the core framework to afford a clean interface with the add-on.

## Starter Projects

We've labeled several 1.1 work items that could be a good place to start if you are a first-time contributor. Members from the Falcon maintainers team will be on hand to answer questions and discuss your ideas.

See also: [Falcon 1.1 starter projects @ GitHub](https://github.com/falconry/falcon/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3A%22Version+1.1%22+label%3Astarter-project)
