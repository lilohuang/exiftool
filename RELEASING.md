# Releasing

This fork publishes as `@lilohuang/exiftool`. Its runtime dependency must be
published first, and the npm `lilohuang` scope must belong to the publisher or
to an npm organization that grants the publisher access.

## Release order

1. Publish `@lilohuang/zeroperl-ts@1.0.11`.
2. Verify that a clean install can resolve it:

   ```bash
   npm view @lilohuang/zeroperl-ts@1.0.11 version
   npm ci
   ```

3. Run the wrapper checks:

   ```bash
   npm test
   npx --yes bun@1.3.14 run build
   npm pack --dry-run
   npm audit
   ```

4. For the first release, authenticate with 2FA and publish the public scope:

   ```bash
   npm login
   npm whoami
   npm publish --access public
   ```

5. Configure token-free trusted publishing after the package exists:

   ```bash
   npm install --global npm@latest
   npm trust github @lilohuang/exiftool \
     --repo lilohuang/exiftool \
     --file publish.yml \
     --allow-publish
   ```

The trust command requires npm 11.15 or newer, write access to the package, and
2FA. For subsequent releases, increment the version, merge the tested change,
and push the tag:

```bash
npm version patch
git push origin main --follow-tags
```
