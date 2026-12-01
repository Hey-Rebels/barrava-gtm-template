# Barrava Website Toolbar for Google Tag Manager

Install your published Barrava toolbar through a Google Tag Manager (GTM) **Web** container. The template has no account ID, API key or other fields. Barrava uses the page’s hostname to find the toolbar. Save the live domain and publish your toolbar before testing. [Barrava Admin](https://app.barrava.com/admin)

## Choose your installation

Use this template when GTM controls which page loads can start Barrava. Keep the generated **Custom HTML** tag if you rely on Barrava’s pre-download Visibility rules, hiding and showing the toolbar during single-page navigation, or custom docked-toolbar spacing. The template does not import those settings. A GTM trigger exception can prevent a download on a fresh page. It cannot unload a toolbar during navigation within the same document.

If you already have a plain Barrava GTM tag, pause it in the same workspace change that adds the new tag. Retain its trigger and consent settings. Check for direct snippets, CMS plugins and app embeds, and use one installation per page.

## Install and preview

1. Download the template file to your computer. In your Web container open **Templates → Tag Templates → New**. In the Template Editor choose **⋮ → Import** and select the file. [Download template.tpl](https://github.com/Hey-Rebels/barrava-gtm-template/releases/latest/download/template.tpl) · [Google’s import guide](https://developers.google.com/tag-platform/tag-manager/templates#export_and_import)
2. Open **Permissions**. The only permission should be **Injects scripts** (`inject_script`), limited to `https://app.barrava.com/Barrava.js`. Save the template.
3. Open **Tags → New → Tag Configuration**, choose **Barrava Website Toolbar**, and give the tag a name. Under **Triggering**, choose **All Pages** for site-wide use or select the pages and events you want.
4. If your site requires consent before loading Barrava, open **Advanced Settings → Consent Settings → Require additional consent for tag to fire**. Select the consent types your site requires and a trigger that fires after your consent platform grants them. A later grant needs another matching trigger if the first one was blocked. The template leaves consent decisions to the container. The loaded widget can use browser storage, report usage and interactions to Barrava, and send customer-enabled analytics. [GTM consent settings](https://support.google.com/tagmanager/answer/10718549?hl=en) · [Barrava privacy policy](https://www.barrava.com/legal/privacy-policy)
5. Save the tag. Open **Preview**, connect Tag Assistant to a page on the saved domain, and reload. Check the tag’s firing status, then visually confirm one toolbar and try a button. The Chrome checker can also confirm the script, published configuration and runtime status for that page. [Barrava Chrome checker](https://chromewebstore.google.com/detail/barrava-the-website-toolb/fdhpihpfdfcmlknmebikphmmjmbooblj)
6. Publish the container, close Preview, and repeat the check on a fresh page load. To remove this installation, pause or delete the tag and publish. To reverse a migration, restore and publish the previous container version after reviewing any other changes it contains.

## Test and troubleshoot

Use a test Web container and a fresh page for each case. In browser DevTools, open **Network** and filter for `app.barrava.com`. Observe the network before running the Chrome checker, which makes its own diagnostic request.

| Test | Expected result |
| --- | --- |
| Exclude a landing page or deny a required consent type | Tag Assistant shows no firing. The tag makes zero Barrava requests. After granting consent, a subsequent matching trigger can load the script. |
| Block the exact script URL with DevTools request blocking and reload | Tag Assistant reports failure. No alternative script URL is requested. Remove the block before the next test. |
| Load on a domain without a published toolbar or an account blocked by billing | The tag can succeed while the page shows no toolbar. Inspect the runtime configuration response and check the saved domain, first publication and billing status. |
| Load on a page or device where Barrava’s published settings hide the toolbar | The script loads. The Chrome checker can report **Hidden on this page**. Check the visibility rules for that device or page. |
| Fire two instances of this template in one container on one eligible page | Both tags succeed and DevTools **Elements** shows one script with the canonical URL. Repeating on a fresh page also loads one copy. Remove the extra test tag afterwards. |

For help, include the page URL, the Tag Assistant firing result, and the Chrome checker’s findings. [Barrava support](mailto:support@barrava.com)

## Gallery release for maintainers

1. Run all tests in the Template Editor’s **Tests** tab. Inspect **Permissions** and run the Preview cases above. Mocked tests skip permission checks. [Google’s template testing guide](https://developers.google.com/tag-platform/tag-manager/templates/tests)
2. An authorised maintainer accepts the Gallery terms in **Info**, exports `template.tpl`, and checks that `___INFO___` includes the `MARKETING` category. Keep the tested template, `metadata.yaml`, Apache 2.0 `LICENSE` and this guide at the root of the public repository’s `main` branch.
3. Commit the tested template in that repository. In a second commit, prepend its full commit SHA and change notes to `versions` in `metadata.yaml`. Keep prior releases. Confirm the documentation link opens publicly and enable GitHub Issues and maintainer email notifications.
4. For the first release, sign in to GitHub with access to the repository and submit its URL from the Gallery. Once the listing is visible, use a fresh Web workspace to search for **Barrava** under **Templates → Tag Templates → Search Gallery**, add it and review the permission. Announce availability after that check. For later versions, users review the update in GTM and republish their container. [Google’s submission guide](https://developers.google.com/tag-platform/tag-manager/templates/gallery) · [Gallery installation and updates](https://support.google.com/tagmanager/answer/9454109?hl=en)
