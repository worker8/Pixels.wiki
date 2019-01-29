## Bitrise
Bitrise CI is used in this project since it supports open source project and has an awesome step editor and some nice integrations.

## How Danger and Android Lint works on new PR
[Danger](https://github.com/danger/danger) is an open source tool used to report warnings back to our Pull Request. In this project, this is setup in a way that every time a pull request is opened, it triggers Bitrise to run.

In Bitrise, there is a step called `Do Anything with Script Step`. In this step, the following is run:

```
bundle install
bundle exec danger
```

`bundle` is a ruby package manager, used to install `danger` itself.
`bundle exec danger` is for running `danger` itself according to `Dangerfile`

Inside `Dangerfile` it describes the how `Danger` should run.

`android lint` is called inside `Dangerfile`, which is a bit hidden, that's why I'm writing this wiki page.

### Caveat
This will only work with Pull Request, so if a build is triggered by a **push**, it doesn't work. 

Here is a brief explanation of how it works:

When `bundle exec danger` is executed, it checks for 2 variables:
- `BITRISE_IO`
- `BITRISE_PULL_REQUEST`

Reference: https://github.com/danger/danger/blob/938d38a8feb31b504c5c9e366b5bbb14218947e0/lib/danger/ci_source/bitrise.rb#L23-L29

If only `BITRISE_IO` is there (this set by Bitrise automatically), you will get the following error:

![screen shot 2018-10-18 at 11 58 29](https://user-images.githubusercontent.com/1988156/47128700-50c4bf00-d2cd-11e8-8a6b-82cc85110858.png)

This is because Danger doesn't know which Pull Request to send those warnings to.

This can happened when you set the `Trigger` in Bitrise using `PUSH`. That means, if you make a `PUSH` a branch to Github, but that branch doesn't belong to any PR. This triggers a build in Bitrise, but `BITRISE_PULL_REQUEST` is not set.

### Debugging Tips
Run `$bundle exec danger dry_run` on your local to simulate how `danger` works on CI. By doing this, you don't have to keep pushing to debug Danger and Lint

### Todo
- [ ] Cache can be enabled so that Ruby Gem doesn't need to be downloaded every time: https://devcenter.bitrise.io/caching/caching-ruby-gems/