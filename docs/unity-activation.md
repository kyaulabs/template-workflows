# Unity activation

Choose the [GameCI activation method](https://game.ci/docs/github/activation/)
for your Unity edition. The workflow examples in this repository are not active
here. Review their triggers, action versions and permissions before copying them
into a project's `.github/workflows/` directory.

## Personal license

1. In Unity Hub, sign in to the account used for CI. Under **Preferences → Licenses**,
   select **Add** and activate a Personal license.
2. Follow the [Personal license instructions](https://game.ci/docs/github/activation/#personal-license)
   to locate the `.ulf` file and release the local seat as appropriate.
3. In the **project** repository, open **Settings → Secrets and variables → Actions**.
   Store the license contents as `UNITY_LICENSE`, the account email as `UNITY_EMAIL`
   and the password as `UNITY_PASSWORD`. Never commit, log or publish these values.
4. Review [Unity CI](../unity-ci.yml) and pass only the inputs required by the
   selected GameCI actions. Run a trusted branch first. Do not expose license
   credentials to pull requests from forks.

For paid licenses or a license server, use the corresponding GameCI procedure
instead of the Personal license steps.

## Legacy manual activation

[Unity Activation](../unity-activation.yml) illustrates the older `.alf` request
flow. It references a retired artifact uploader; do not install it unchanged.
Only use this flow if your Unity version and license still support it.

After updating and reviewing the actions, run **Unity Activation** from the
project's Actions tab. Download the request artifact, extract the `.alf` file
and submit it at [Unity manual activation](https://license.unity3d.com/manual).
Keep the returned `.ulf` private and configure the project secrets as above.
