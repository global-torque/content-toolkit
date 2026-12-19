# Changelog

## Unreleased

- Rejected image-srcset URLs that contain ASCII whitespace or start or end with
  a comma. Such a URL previously produced an attribute that image-candidate
  parsing resolved into different URLs than the host built, dropping or
  substituting variants without any error. Internal commas remain valid.

## 0.2.0 - 2026-09-09

- Release the reviewed public package with an ordinary version on npm.
- Preserve the public API and behavior from 0.2.0-beta.8.
- Resolve dependency advisories in fast-uri, brace-expansion, js-yaml,
  nanoid, PostCSS, and Vitest using compatible patched versions.

## 0.2.0-beta.8 - 2026-07-13

- Restored the independently reviewed public source after the temporary
  default-branch quarantine and repinned CI to the current governance workflow.
- Minted a new prerelease identity so the superseded beta.7 candidate bytes are
  never reused for npm publication.

## 0.2.0-beta.7 - Superseded local candidate

- Prepared the independently reviewed 0.2 source for protected public `main` with
  SHA-pinned CI, public API governance, clean-source artifact manifests, and
  provenance workflow.
- Removed a backtracking terminal-slash expression from caller-controlled path
  normalization and added an adversarial long-separator regression.
- Supersedes the dirty-tree beta.6 implementation artifact; beta.6 remains
  historical local evidence and must not be uploaded or retagged.

## 0.2.0-beta.6 - Unreleased

- Replaced the destructured `createImageSrcset()` implementation parameter
  with its named public `CreateImageSrcsetOptions` input so API Extractor and
  API Documenter emit one accurate signature and parameter table.
- Supersedes `0.2.0-beta.5`; the beta.5 artifact remains immutable but is not
  approved because its generated API reference contained a phantom
  `(not declared)` parameter.

## 0.2.0-beta.5 - Unreleased

- Inlined the distributive typed-search helper so the committed public API
  report contains no forgotten-export warning.

## 0.2.0-beta.4 - Superseded local candidate

- Required plain-object root frontmatter and guaranteed that derived root
  overrides survive omitted non-enumerable source properties.
- Locked comparator inputs before host sorting, froze implementation
  prototypes, and captured default index-page policy without retaining the
  caller's mutable options object.
- Preserved tuple shapes in deep-readonly types, returned frozen path segments,
  rejected boxed and non-string custom-normalizer results, and used the
  intrinsic Date timestamp operation while sorting hostile input records.
- Made node ownership unforgeable, froze the reachable implementation
  constructors, rejected prototype-created or foreign scope nodes, and clamped
  node-level searches to their receiver subtree.
- Hardened the shared publication gates to reject private dependency specs,
  product-specific packed content, and source maps that escape the package.
- Accepted genuine cross-realm dates and plain records, and preserved the
  package's immutable date views across repeated normalize, tree, and sort
  pipelines.
- Promoted and validated own semantic `url`, `rawUrl`, `draft`, and configured
  path/source descriptors without executing accessors; malformed visibility or
  path values now fail closed.
- Supported ordinary closed interfaces and open parsed-frontmatter records,
  while restricting closed-interface path keys to optional or required string
  fields.
- Made scalar filters use SameValueZero, added immutable publish-date typing,
  and kept indexed and scan lookup behavior aligned for `NaN` and path values.
- Resolved exact canonical tree/index keys before non-idempotent host
  normalization, retained default URL indexes, and made stored node URLs
  self-resolving across repeated terminal `index` paths.
- Returned `null` instead of self-navigation for singleton sibling sets and
  introduced node-only find options that cannot escape the receiver subtree.
- Rejected path-segment boundary whitespace, captured mutable callback policy
  once, and eliminated formatter/srcset time-of-check/time-of-use re-reads.
- Froze every split-path result and preserved hidden custom semantic fields,
  sparse arrays, root cycles, symbols, and safe dangerous own keys.
- Never publish this candidate. Its generated public API report contained an
  `ae-forgotten-export` warning for the private `ContentFieldMember` helper.
  Its local tarball SHA-512 was
  `dd38aee62cf630935f4378b56d8cf0b213b0e9efca797b39b228b838809db307c2fc1adefe4fd85947586c7119cc701d0b88204eb3c15c231c9e8bb6f2fa216e`.

## 0.2.0-beta.3 - Superseded local candidate

- Preserved sparse-array indices, root cycles, enumerable symbols, and
  dangerous own keys without attacker-controlled prototype changes.
- Rejected accessors before draft/path inspection, aligned indexed/scan
  equality and foreign-node scope, and restricted indexes to primitive values.
- Normalized required and scan lookup values once and hardened transformed
  segments/tree paths against browser separator and dot canonicalization.
- Hid mutable tree indexes behind native private fields, froze tree/node
  facades, and rejected calls to construction-only mutation hooks.
- Treated blank path-index values as absent and cloned dates through the Date
  intrinsic without executing hostile own accessors.
- Failed unresolved API Extractor exports explicitly.
- Never publish this candidate. Exact-artifact adversarial review found that
  malformed root frontmatter could omit the required URL, host comparators and
  mutable prototypes could bypass runtime immutability, and the default
  index-page normalizer retained caller-owned options. Its local tarball
  SHA-512 was
  `99942668c77107a9ef8ffbc61a1932d1c1c43c07acca7e0d95889f306b9fb401b9bd7c4b5b0138b24e8abbc55cfdb707d884f615edbc50c8e07894ab1c0b0c8a`.

## 0.2.0-beta.2 - Superseded local candidate

- Fixed single-pass tree path normalization, including preserved index nodes and
  non-idempotent host normalizers.
- Made records and nested structured metadata detached and deeply immutable,
  including runtime-protected dates and deep-readonly public types.
- Rejected unsafe dot segments, executable/accessor metadata, and unsupported
  class instances.
- Froze every returned collection, made route casing locale-independent in
  private adapters, sanitized invalid srcsets, and split UI content contracts by
  consuming surface.
- Added strict type-aware linting, formatting, enforced coverage above
  90/90/85, inline source-map sources, generated API reference, and a committed
  API report.
- Never publish this candidate. Adversarial review found unsafe `__proto__`
  assignment, collapsed sparse arrays, split root cycles, accessor execution,
  and inconsistent lookup normalization. Its local tarball SHA-512 was
  `0d31c4b1ec7998f09b4fd7a23880c2ac585cb56f74745a877ae48b7f777cca8635effad3ac837cf559e1e2cfcfd6417fb8ab86e4a6d4d11010a0597196a20a51`.

## 0.2.0-beta.1 - Superseded local candidate

- Never publish this candidate. Declaration maps referenced omitted source files
  without embedded source content. Its recorded local tarball SHA-512 was
  `fea0c4d69ed51d5b6856220ce4c4059e3137e892a74f09b8a220d480758f0dd4e2ef20bac05896b24c3e119c0c6e6fc745fed061a3e8f3ddc2e2c568ae017c30`.

## 0.2.0-beta.0 - Superseded local candidate

- Froze publication after the 0.2 audit invalidated the earlier readiness
  assessment; the breaking immutable, product-neutral API is under hardening.
- Replaced product frontmatter aliases with `ContentRecord`.
- Made normalization detached and removed image, summary, cover, slug, filer,
  and transliteration policy.
- Added path-segment formatting, generic image srcsets, typed tree errors,
  index-page policy, readonly snapshots, and stable non-mutating sorting.
- Never publish this candidate. Its recorded local tarball SHA-512 was
  `08416586d28b09e1c4d0663a31e23005b927682ada7e2af840e4adb95bba248398e2332934d54828eb6a7c26a4dc5393c998d605bb1f2a2f620c5f2df84ef8ea`.

## 0.1.0

- Prepared content helpers for Global Torque public release with explicit
  dist-based package exports.
- Consolidated the former content contracts and content helpers into
  `@global-torque/content-toolkit`.
- Added explicit legacy cover-image mapping options and kept strict top-level
  image normalization as the default.
