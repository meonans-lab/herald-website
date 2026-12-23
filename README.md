# Herald official website

Static multilingual website for Herald, an independent RSS and Atom reader for Android.

- Live site: https://meonans-lab.github.io/herald-website/
- Source: `meonans-lab/herald-website`; publishing branch `main`, root directory.
- English (root), Russian (`ru/`), Ukrainian (`uk/`), Spanish (`es/`): home, About, Sources, Contact, Privacy Policy and guide library. The root contains the sitemap, shared styles, local images and scripts.

## Publication and review

GitHub Pages was restored on 23 December 2026. Keep Settings → Pages configured to Deploy from a branch, `main`, `/(root)`. Check deployment status and live URLs after an approved merge; never publish or merge automatically.

1. Make changes in a separate branch and open a pull request for owner review.
2. Check navigation, translated pages, canonical and alternate-language links, sitemap and local assets. Confirm language switching and the direct [contact](https://meonans-lab.github.io/herald-website/contact.html) and [privacy policy](https://meonans-lab.github.io/herald-website/privacy.html) URLs without signing in.
3. Check public content against the actual released application. The owner separately approves merging, any policy update and changes in Google Play.

## Privacy and content

- The four privacy pages describe app data, network requests, manual exports, Android backup, communications and website hosting. They are published policies, not placeholder drafts. Version 106-B is a QA build, not a confirmed public release.
- `language.js` stores the selected language locally in browser localStorage (`herald-language`); on the English home page it may redirect to the saved language. The website's policy also describes GitHub Pages hosting. Do not claim the site uses no JavaScript or no storage.
- The Sources page describes user-selected RSS and Atom sources and attribution; do not imply that all publishers are installed or endorsed.
- [106 privacy update proposal](PRIVACY_106_DRAFT.md) is a review document, not the published policy. Verify the final app behavior, translations and policy date before applying it to the four HTML pages. Do not merge a public policy change before the owner approves it.
- Keep contact details consistent with the actual in-app links and the Google Play listing; verify the latter separately.
