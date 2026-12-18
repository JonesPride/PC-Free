# PC-Free — Website, Cloud Desktop Concept & Roadmap

Repository: `JonesPride/PC-Free`  
Snapshot date: 2026-12-18  
Reviewed baseline: [`be358ac`](https://github.com/JonesPride/PC-Free/commit/be358aca01d42e04e7e272578fe2082d1bc7c8d7) on `main`.

This is a documentation snapshot of the repository tree, relevant source and documented plans, not a claim that all described features are live. Proposed work and unverified capabilities are labeled separately.

## Mind map

```mermaid
mindmap
  root((PC-Free))
    n1[Repository scope]
      n2[Fork of PC-Free cloud desktop project]
      n3[Public static documentation website]
      n4[Browser-based Windows environment concept]
    n5[Current tracked website]
      n6[index.html — landing page]
      n7[style.css — presentation]
      n8[index.js — menu, scrolling and FAQ interactions]
      n9[quickstart.html — onboarding guide]
      n10[docs.html — documentation]
      n11[faq.html and Compare.html]
      n12[privacy.html, robots and sitemap]
      n13[Images and video assets]
      n14[PC-Free-WEB-ANTIGUA — old site reference]
    n15[Documented deployment concept]
      n16[GitHub Codespaces or local Docker host]
      n17[README sample Compose definition]
        n18[Upstream dockurr/windows image]
        n19[Windows 10 and optional Windows 11 setting]
        n20[Resource allocation and environment variables]
      n21[Browser access via noVNC]
      n22[Optional RDP]
      n23[Named data volume in sample]
    n24[Verification boundaries]
      n25[No tracked root Compose file or devcontainer in reviewed tree]
      n26[No tracked automated test or CI workflow]
      n27[Windows boot and host virtualization not tested]
      n28[Cost, quotas, licensing and availability not verified]
    n29[Security and persistence]
      n30[Keep credentials outside tracked files]
      n31[Require private, authenticated access]
      n32[Confirm storage durability and backup]
      n33[Volume deletion is destructive]
      n34[Avoid promises of unlimited free hosting]
    n35[Next milestone — reproducible setup]
      n36[Reconcile documentation with actual tracked configuration]
      n37[Verify host compatibility and resource costs first]
      n38[Test start, stop and private browser access]
      n39[Test restart persistence and separate backup restore]
      n40[Review licensing and network exposure]
      n41[Document verified setup rather than untested claims]
```

## Text outline

- Repository scope
  - Fork of PC-Free cloud desktop project
  - Public static documentation website
  - Browser-based Windows environment concept
- Current tracked website
  - index.html — landing page
  - style.css — presentation
  - index.js — menu, scrolling and FAQ interactions
  - quickstart.html — onboarding guide
  - docs.html — documentation
  - faq.html and Compare.html
  - privacy.html, robots and sitemap
  - Images and video assets
  - PC-Free-WEB-ANTIGUA — old site reference
- Documented deployment concept
  - GitHub Codespaces or local Docker host
  - README sample Compose definition
    - Upstream dockurr/windows image
    - Windows 10 and optional Windows 11 setting
    - Resource allocation and environment variables
  - Browser access via noVNC
  - Optional RDP
  - Named data volume in sample
- Verification boundaries
  - No tracked root Compose file or devcontainer in reviewed tree
  - No tracked automated test or CI workflow
  - Windows boot and host virtualization not tested
  - Cost, quotas, licensing and availability not verified
- Security and persistence
  - Keep credentials outside tracked files
  - Require private, authenticated access
  - Confirm storage durability and backup
  - Volume deletion is destructive
  - Avoid promises of unlimited free hosting
- Next milestone — reproducible setup
  - Reconcile documentation with actual tracked configuration
  - Verify host compatibility and resource costs first
  - Test start, stop and private browser access
  - Test restart persistence and separate backup restore
  - Review licensing and network exposure
  - Document verified setup rather than untested claims

## Recommended next milestone

Verify the documented deployment approach on an authorized suitable host with a tracked configuration, licensing review, resource/quota checks, private access and backup/restore tests before making availability or cost claims.

## Verification status

- No tracked GitHub Actions workflow was found in the reviewed tree. No tests or deployment were run for this map.

## Source references

- [`README.md`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/README.md)
- [`index.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/index.html)
- [`index.js`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/index.js)
- [`docs.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/docs.html)
- [`quickstart.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/quickstart.html)
- [`faq.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/faq.html)
- [`Compare.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/Compare.html)
- [`privacy.html`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/privacy.html)
- [`docs/wiki/Architecture.md`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/docs/wiki/Architecture.md)
- [`docs/wiki/Testing & CI.md`](https://github.com/JonesPride/PC-Free/blob/be358aca01d42e04e7e272578fe2082d1bc7c8d7/docs/wiki/Testing%20%26%20CI.md)

Update this file when the application architecture, roadmap or acceptance evidence changes.
