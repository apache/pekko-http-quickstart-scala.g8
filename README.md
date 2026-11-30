## Apache Pekko HTTP quickstart in Scala

You can use [Giter8][g8] to create your own project from the quickstart.

Prerequisites:
- JDK 8
- sbt 1.9.x or higher

Open a console and run the following command to apply this template:
 ```
sbt new apache/pekko-http-quickstart-scala.g8
 ```

You can also install [Giter8](http://www.foundweekends.org/giter8/setup.html) and install using:
 ```
g8 apache/pekko-http-quickstart-scala.g8
 ```

This template will prompt for the following parameters. Press `Enter` if the default values suit you:
- `name`: Becomes the name of the project.
- `scala_version`: Specifies the Scala version for this project.
- `pekko_http_version`: Specifies which version of Pekko HTTP should be used for this project.
- `pekko_version`: Specifies which version of Pekko should be used for this project.
- `organization`: Specifies the organization for this project.

The template comes with the following sources:

* `QuickstartApp.scala` -- contains the main method which bootstraps the application 
* `UserRoutes.scala` -- Pekko HTTP `routes` defining exposed endpoints
* `UserRegistry.scala` -- the actor which handles the registration requests
* `JsonFormats.scala` -- converts the JSON data from requests into Scala types and from Scala types into JSON responses

Once inside the project folder use the following command to run the code:
```
sbt run
```

Template license
----------------
Written in 2017 by Lightbend, Inc.

To the extent possible under law, the author(s) have dedicated all copyright and related
and neighboring rights to this template to the public domain worldwide.
This template is distributed without any warranty. See <http://creativecommons.org/publicdomain/zero/1.0/>.

[g8]: http://www.foundweekends.org/giter8/

## Organize Scala imports

Generated Scala projects include Scalafix. Run `sbt sortImports` from the
generated project to organize main and test imports and remove unused imports.

This uses Scalafix 0.14.10 and the OrganizeImports grouping from
[apache/pekko#3342](https://github.com/apache/pekko/pull/3342). Relative imports
remain unexpanded and adjacent to their root import.

The template defaults to sbt 1.13.0, which is compatible with its build plugins.
The `sbt_version` template parameter remains overridable.

## Contributing to this template

Use a descriptive title for pull requests to this template repository.
A prefix such as `fix:` or `doc:` is optional. Individual commits do not need a prefix.
Maintainers can edit the final commit subject when squash-merging.

### Reviewing changes

**Check new-file license headers before pushing or merging.** List added files separately against the
target mainline (for example, `git diff --name-only --find-renames --diff-filter=A upstream/main...HEAD`).
For stacked pull requests, also compare against the direct parent branch to identify the files added
by this layer. Check the origin and header of each added file. New source and test files written
independently must use the repository's standard ASF Apache-2.0 header without Akka attribution.
Using an existing API or independently implementing equivalent behavior does not make a file
Akka-derived. If you copy or adapt upstream code, check its license and preserve the required notices.
Passing formatting, tests, or CI does not replace this check.

**Keep a stack of focused commits during development and review.** Each commit should explain one
coherent change. Append focused commits for review feedback so reviewers can see what changed
since the previous round. Do not squash or force-push simply to tidy a branch under review.
If the pull request is squash-merged, squash at merge time. For separately reviewable changes
that depend on each other, use stacked pull requests and identify the order in the descriptions.
