Some tips and tricks for advanced users.

## Home screen button

On Android, iOS and Windows it is possible to add a Reacticz icon to your home screen. When launched from it, Reacticz will appear fullscreen (ie without url bar or browser buttons) - looking pretty much like a native app.

See [this guide](http://www.howtogeek.com/196087/how-to-add-websites-to-the-home-screen-on-any-smartphone-or-tablet/) for platform-specific guidance on how to create home screen shortcuts.

## Multiple dashboards on the same device

Running out of screen space? Want to have separate dashboards for separate rooms or occasions?

You can actually create more than one Reacticz dashboard on a given device/browser, thanks to an experimental feature introduced in v0.1.9. Add `?2` to the url of your Reacticz dashboard (for example on the public server: `http://reacticz.t0m.fr?2`) and you'll land on a new empty dashboard. The server settings are shared between all dashboards, but the device selection and layout will be specific to each. There is virtually no limit in the number of alternative dashboards you can create this way (`?3`, `?4`, `?1337`... etc.).

**Note for iOS users**: on Android, adding an alternative dashboard to your home screen will work as expected. However on iOS, this operation creates a sandboxed version of the page every time, meaning that a new blank Reacticz dasboard will be created every time. You can use the URL-based config sharing options from the About page to copy your settings to the new sandboxed app.