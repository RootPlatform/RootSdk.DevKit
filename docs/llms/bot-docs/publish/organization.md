---
path: bot-docs/publish/organization.md
audience: bot
category: guide
summary: Every App and Bot on Root belongs to a developer organization. Each organization has one owner, who verifies their identity once.
---

# Organization and identity verification

Every App and Bot on Root belongs to a developer organization. Each organization has one owner, who verifies their identity once. After that, the organization can publish to the store with no review step at Root.

## Create or join an organization

The first time you sign in to the [Root Developer Portal](https://dev.rootapp.com), you do one of these:

- **Create an organization.** You become its owner. People on Root see the organization name on your store listings. Use 3 to 32 characters. You can rename it once every 30 days.
- **Join an organization.** Open the invite link the owner sent you and accept it. You become a member.

## Verify your identity

The owner verifies their identity through Stripe, Root's verification partner. Stripe checks a government ID with your photo and a selfie, and Root stores the result of the check, not the images. The [Developer Privacy Notice](https://www.rootapp.com/developer-privacy-notice) explains what Root keeps.

You need:

- A verified email address on your Root account. Verify it in the Root app first, or the Developer Portal can't start the check.
- A valid government ID with your photo, such as a passport, driver's license or national ID card.
- A camera. If your computer doesn't have one, Stripe lets you continue on your phone.
- To have reached the age of majority where you live.

Each person can have one developer account.

To verify:

1. Sign in to the Developer Portal. Until you are verified, it opens the verification page.
1. Select **Start verification**. The portal sends you to Stripe.
1. Take a photo of your ID, then a selfie.
1. Stripe sends you back to the portal. Most checks finish within a few minutes, and the portal updates when yours does.

When the check passes, your organization is certified and can release to the store. You don't need to ask Root for anything.

Until the owner is verified, the Developer Portal shows only the verification page. You can't create a project, make a `DEV_TOKEN`, upload or release.

## Members

Members don't verify their own identity. They work under the owner's verification.

- Only the owner invites and removes members. On the **Team** tab of **Settings**, the owner makes an invite link. Each link works for one person for 7 days and is only shown once.
- Members and pending invites count toward the organization's limit, shown on the **Team** tab.
- When a member is removed or leaves, the `DEV_TOKEN`s for all of the organization's Apps and Bots stop working. Everyone who still needs one makes a new one.
- The owner can't leave the organization. The owner can make a verified member the new owner.
- If you already have Apps or Bots when you accept an invite, the invite page tells you what happens to them before you join.

If you are a member and the portal sends you to the verification page, the owner hasn't verified yet. Ask them to verify.

## Organizations created before December 15, 2026

Owners of organizations created before December 15, 2026 have until February 13, 2027 to verify. Until then, the portal shows a banner and everything works as before. After that date, the portal shows only the verification page until the owner verifies. Section 7(b) of the [Developer Terms](https://www.rootapp.com/developer-terms-of-service) explains what happens to Apps and Bots in the store if the owner doesn't verify.