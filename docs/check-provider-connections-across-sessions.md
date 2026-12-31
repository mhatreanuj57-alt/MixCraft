# Check provider connections across sessions

## Check GitHub identity

Use a test account linked to a known GitHub profile and reopen the provider view.

Compare its displayed identity against the selected profile before testing repository actions.

## Check npm package ownership

Use a test profile with one known package and inspect the package list.

Compare package scope and name together to distinguish similarly named packages.

## Check Vercel project context

Choose a test deployment with a known project and environment.

Verify the displayed project and environment agree before following any deployment link.

## Exercise a cancelled authorization

Start a provider connection in a development workspace and cancel at the consent screen.

Return to the app. A cancellation must not appear as a connected provider.

## Verify session separation

Use two disposable accounts in separate browser profiles with distinct provider connections.

Confirm each dashboard shows only its own connection metadata. Keep tokens out of screenshots.
