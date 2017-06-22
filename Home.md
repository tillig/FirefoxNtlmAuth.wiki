:warning: **Firefox Forcing Deprecation of This Plugin**

Firefox is updating its plugin model to WebExtensions [so you can no longer access application settings](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Comparison_with_the_Add-on_SDK#Settings). Given all this plugin does is modify app settings using a nicer UI, this effectively deprecates my plugin as soon as WebExtensions are the only plugins supported. This appears to be happening around the Firefox 52 / 53 timeframe. There's nothing I can do about it, so... sorry. It's been a good run.

---

# Finding the Tools Menu
The new Firefox UI doesn't display the old File/Edit/Tools menu bar by default. Push the `Alt` key to make it show up. `Alt+T` will open the Tools menu directly.

Note: If you have "Never Remember History" set, you won't see the extension in the Tools menu. See: [Issue #26](https://github.com/tillig/FirefoxNtlmAuth/issues/26).

# Adding Sites

When adding a site to the list of integrated-authentication-enabled sites, it may at first appear to not be working. This is usually because the site entered isn't actually the site that is asking Firefox for your credentials. Here are some tips to help you get it working:

  * **Don't use wildcards.** Wildcards (`*`) are actually valid characters in a URL. Instead, just put the site. For example, `http://mysite` rather than `http://mysite/*`.
  * **Remove the trailing slash.** It may be that the site asking for your credentials is identifying itself without a trailing slash - try removing it. For example, `http://mysite` rather than `http://mysite/`.
  * **Consider omitting the protocol.** If you have a site where you use both http and https, you can just specify the site name. For example, `www.mysite.com`.
  * **Consider only listing the domain.** You can specify just a domain like `somedomain.org` rather than listing every site in that domain. This helps in local intranet scenarios.
  * **Consider enabling non-FQDN pass-through**. If you're just trying to enable pass-through for sites on your local domain, click the checkbox at the bottom for enabling pass-through on all non-FQDN sites. That way, if you only specify the hostname (`sharepoint`) without the full domain (`sharepoint.mylocaldomain.com`) you'll get pass-through auth without having to list every single local site.
  * **Look at what the authorization box asks for.** Try logging into the site before adding it to the list of NTLM-enabled sites. The box that pops up ("Authentication Required") and asks for your username and password should have a line at the top that says "Enter username and password for <site URL>" and show you the URL to the site asking for credentials. That is what you should put in the list of NTLM-enabled sites.

# Enabling Pass-Through for All Local Sites
If you are on a local network (home, work) with a lot of sites where you might have them addressed by the non-fully-qualified-name (`http://mysite`) or the fully qualified name (`http://mysite.mydomain.local`) then you can get pass-through auth to work by doing these two steps:
  * **Add your domain to the list.** Don't include a protocol or a server name. Using the example above, you'd add `mydomain.local` to the list.
  * **Check the "Enable pass-through on all non-FQDN sites" box.** You'll see this at the bottom of the dialog.

# If You Already Manually Configured Settings...

**For more advanced Firefox users**, if you have already configured settings in one of these Firefox keys...

```
network.negotiate-auth.trusted-uris
network.negotiate-auth.delegation-uris
network.automatic-ntlm-auth.trusted-uris
```

...you **may lose settings the first time you use this add-on.** This add-on keeps these settings synchronized (to keep things simple) and primarily keys off the `network.automatic-ntlm-auth.trusted-uris` setting. On first run of the add-on, everything gets synchronized with that value. If you have different values in the other keys, those values may be lost.

**If you have a complex setup that requires different settings in different keys, this add-on isn't for you.** If you're in that situation, you're already advanced enough to not really need this add-on anyway.

**If you don't know what any of this means** you're probably *just fine* to use the add-on.

# Behind the Scenes

When you add a site to the list of integrated-authentication-enabled sites it allows Firefox to start using pass-through authentication on that site. It uses the [integrated authentication configuration keys](https://developer.mozilla.org/en/Integrated_Authentication) already built into Firefox. As such, the URLs entered can't use wildcards or special formatting - they need to be what Firefox expects.

If you need to manually manipulate the setting outside of the add-on, simply type "about:config" in the Firefox address bar and hit Enter. If you're shown a warning, click the button to let you through and view settings. In the "Filter" box that appears at the top of the list of settings, copy and paste this:

`-uris`

You will see the three configuration keys for SPNEGO (integrated) auth:
```
network.negotiate-auth.trusted-uris
network.negotiate-auth.delegation-uris
network.automatic-ntlm-auth.trusted-uris
```

You can then modify the list of authorized sites manually.

The automatic non-FQDN pass-through is handled by two keys introduced in Firefox 13:
```
network.negotiate-auth.allow-non-fqdn
network.automatic-ntlm-auth.allow-non-fqdn
```

**IMPORTANT: This add-on does not actually DO the authentication.** Firefox itself already has built-in NTLM (Windows pass-through) and other integrated authentication, it's just not obvious how to get it to work. This add-on makes it easy to configure Firefox to use its already-existing features, but _it does not do the authentication proper_.

# If You Can't See The Menu...

If you are having trouble finding the menu from the add-on, here are some troubleshooting steps:

  * Make sure you hit the `Alt` key to see the `Tools` menu, or hit `Alt + T` to open the `Tools` menu directly. You should see "Integrated Authentication Sites" in that menu.
  * If you use "Never Remember History" you may not see the entry in the `Tools` menu. Not sure why; this plugin doesn't access browser history.
  * If you don't see "Integrated Authentication Sites" in the `Tools` menu, try uninstalling the add-on and then reinstalling it.
  * If you still don't see it...
    * [Create a new Firefox profile](https://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles) just for testing that has no other add-ons or extensions installed. Install the add-on using that test profile and see if it shows up. If it does, it indicates there may be a problem with your Firefox profile.
    * As a last resort, [try resetting Firefox, which fixes many problems](https://support.mozilla.org/en-US/kb/reset-firefox-fix-most-problems). You will have to reinstall your add-ons, but most other data is kept.

I have had a few issue reports where people can't find the menu, but **I can't reproduce the issue**. I had one person who reported it solve the problem and **it was a problem with their local Firefox profile**.

If you can't see the menu and you've followed all the troubleshooting steps, [feel free to file an issue](https://github.com/tillig/FirefoxNtlmAuth/issues) but **please include steps to reproduce, details on your OS version, Firefox version, etc.** Again, I've as yet been unable to reproduce it, so these steps and additional information is really important.