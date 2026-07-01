## Campaigns

### Supported campaigns

These campaigns have owners that will to keep them up to date for each release of Retribution. They might still be (frequently) incompatible on the preview branch, but they should be fixed before release.

[dcs-retribution/resources/campaigns/](https://github.com/dcs-retribution/dcs-retribution/tree/dev/resources/campaigns)

### Unsupported campaigns

Every other campaign has no owner. **When they break they will be removed from Retribution**. If you don't want to see those campaigns disappear from Retribution, you can volunteer to maintain them.

## Becoming a campaign maintainer

If there is a campaign with no owner that you want to volunteer to own, join our Discord (link on the project's main page) and let us know in the #campaign-maintenance channel (you don't need approval, we just want to know). Edit this page and add the campaign to the Supported Campaigns section.

If there's an _owned_ campaign that you just wish was more frequently updated in the preview build, reach out to the owner in the #campaign-maintenance channel on Discord. The owner may want to keep their role in that campaign, but they might also be glad to hand off the burden :)

To send us campaign updates, send us a Pull Request with your updates . If you don't know how to do so but want to learn, the [GitHub docs](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/working-with-your-remote-repository-on-github-or-github-enterprise/creating-an-issue-or-pull-request) can help. If you don't know how to use GitHub and _don't_ want to learn, that's okay too :) Just file a bug using the [Campaign Update template](https://github.com/dcs-retribution/dcs-retribution/issues/new?assignees=&labels=campaign-update-submission&template=campaign_update.md&title=Update+for+%3Ccampaign+name%3E) with the updated files attached. We won't be able to respond as quickly as we can to a PR, but we'll get to it.

We don't recommend anyone take on more than one or two campaigns, perhaps more if they're small. Spreading yourself too thin means you have less time to focus on each campaign, and we'd rather have a few great campaigns than many that work.

## Resources

* [Campaign design guide](Custom-Campaigns) — how to author and structure a campaign, including the campaign YAML format
* [Campaigns directory](https://github.com/dcs-retribution/dcs-retribution/tree/dev/resources/campaigns) — the shipped campaign files you'll be editing
* [Issue tracker](https://github.com/dcs-retribution/dcs-retribution/issues) — report or track campaign breakage
* [Campaign format version details](https://github.com/dcs-retribution/dcs-retribution/blob/dev/game/version.py) — the `CAMPAIGN_FORMAT_VERSION` constant; check this when a campaign needs migrating to a newer save/campaign format