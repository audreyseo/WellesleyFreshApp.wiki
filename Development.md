The Short Version
=================
Using command-line git, `git clone` this repository and open up the project in Xcode.


The Long Version
================
First, download Xcode from the Apple App Store. (Do this first because it takes an incredibly long time.)

Install the [command-line git tools][2] for Mac if you have not already, then open up Terminal (use Finder to search for it in the Applications folder, it should be in `/Applications/Utilities/`) and type (or copy and paste) the following line into the command line prompt:

```
git clone https://github.com/audreyseo/WellesleyFreshApp.git
```

This should download this repository to your computer. If you aren't entirely sure where Terminal put the repo, type the following line into the command line prompt window that you used to run the `git clone` command,

```
open .
```

and it will bring you to a new Finder window where there should be a new WellesleyFreshApp (or something of the sort) folder.

Once Xcode has downloaded, you can open the folder that was downloaded in Xcode by going to File>Open, and using the file browser, clicking on the folder, and then clicking the "Open" button. This should open the application in Xcode, and you should be set to make additions/alterations.

In order to test the app on your own device, you will need to have an Apple Developer account, which is free. If you don't have one, [sign up here][1].

[1]: https://developer.apple.com/account/
[2]: https://git-scm.com/downloads