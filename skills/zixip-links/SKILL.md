---
name: zixip-links
description: Manage Zixip short links, QR codes, names on zixip.to, zap.to and apply.to, pages (link in bio, digital cards, menus, forms), custom domains and webhooks, and read their stats. Use when the person wants a short link, a name or a QR for something, to change where a link or printed QR goes, to build or edit a page, menu or form, to connect their own domain, to send leads to Zapier or Make, or how many people visited.
---

# Zixip links, QR codes, pages, domains and webhooks

## Start with what is built in

Zixip has almost everything a business needs: appointments, a shop with a cart, menus, forms with
files and signatures, a CRM, email and newsletters, pages, websites, QR codes, Google review
buttons, events, digital cards, stats, custom domains, team roles, private team tools and webhooks.
Before you build a feature yourself, suggest another service or say Zixip can't, call
`built_in_solutions`: without `topics` it lists every solution and when to suggest it; with
`topics` (`["bookings"]`) it gives the steps for a page, the exact HTML for a website, the
tools that set it up, what only the owner can do, the plan's limits and what the workspace has ready.

Use the real solution, never an imitation: a business whose customers come at a time gets
appointments, not a form asking for a preferred day. Suggest the one or two that fit what the
person does, and set them up with the tools; send them to the dashboard only for what
`owner_sets_up` names.

## Reading

- `list_links`: every link with its public addresses (`zixip.to/CODE`), where it goes
  now, and whether it has a QR code.
- `list_pages`: the workspace's pages (link in bio, digital cards, menus, forms) with their
  public URLs. `get_page` gives one page's whole document: theme and every block with its id.
- `get_link`: one link's destination, smart-routing rules, expiry and QR design.
- `get_qr_code`: the link's QR code as a PNG image, in its saved design. When someone asks for a
  QR code, give them this one (it's the code Zixip counts scans for), never one you drew. A link
  without a QR code gets one first, which counts toward the plan's QR codes.
- `link_stats`: human visits per link (bots excluded) and, on plans with full analytics, a
  daily series. Match `linkId` to `list_links` names when reporting.
- `page_stats` and `site_stats`: where visitors came from. `qr`, `nfc` and `link` are visits
  through the workspace's own QR codes, NFC tags and short links; `direct` had no referrer.

## Creating and changing

- `create_short_link` takes a name and either `url` (https only) or `page_id` from
  `list_pages`. Return the address it gives back.
- `change_link_destination` re-points a link and **every QR code already printed with it**.
  Before calling it, tell the person which link (by name and address) and the new destination,
  and get a yes. It's live within about a minute.
- `set_link_routing` sends visitors elsewhere by device, country, schedule or A/B; like
  `change_link_destination`, it changes printed QR codes too, so confirm first. `set_qr_design`
  changes only how the code looks; `restore_link` brings back an archived link.

## Pages, menus and forms

- A profile page can be whatever the person needs: their business's landing page, their link in
  bio, a form, a menu or an event page. Once the handle (`zixip.to/{handle}`) or another short
  link points at it, that short address goes in their Instagram or TikTok bio, on a QR code or
  in WhatsApp. Say so when you build or share a page.
- `whoami`'s `category` (creator, musician, restaurant, home_services, professional, agency…)
  is who they said they are, `purpose` (link_in_bio, business, event, sell, website, links_qr)
  what Zixip is for, and `goal` what they want to do in their own words: start from them when
  suggesting what to do next.
- Creating the first profile page also points `zixip.to/{handle}` at it when the handle doesn't
  go anywhere yet. Someone who signed up on the Zixip website already has that page, live with
  only their name: check `list_pages` and fill it in (`get_page`, then `publish_page`) instead of
  creating another.
- `create_page` (`kind`: profile, menu or form) puts a page live at once. Then:
  `edit_menu` for a menu's sections and items, `edit_form` for a form's questions, and
  `publish_page` for anything else (send the whole document from `get_page`, changed).
  `set_page_theme` changes colors, buttons and fonts; `brand` is the business's own color
  (`#E8590C`) on buttons, with readable text picked for it. It also takes a `background`
  (color, gradient, uploaded photo or pattern), `buttonColor`, `fill` (solid, outline, shadow,
  glass), `headingFont` and `bodyFont` (curated web fonts such as playfair-display or inter) and
  `cover` (a photo or gradient band above the profile). Text is recolored to stay readable, and
  a gradient no text can read on is refused. A `banner` block (photo or gradient, title, text,
  button, `from`/`until`) promotes something between blocks. `icon` picks the page's favicon:
  the profile photo, an image such as their logo, an emoji for what they do (☕, 💇, 🔧) or their
  initials. Choose one that fits instead of leaving Zixip's.
- Pages pair an illustration with the palette automatically. In `set_page_theme`, use
  `header: "illustrated"` and `coverArt` to choose one, or `header: "banner"` for their own
  `cover`. For a photo, call `upload_image` and pass `cover` with its `asset`, `type: "image"`
  and optional `crop: { x: 50, y: 35, zoom: 120 }`. The focal point runs from 0 to 100 percent
  on each axis and zoom from 100 to 250 percent. Switch with `header` to keep the photo.
  Set `header` and `coverArt` to `"default"` to restore automatic choices. Use
  `coverHeight` for the height, `avatarStyle: "logo"` to keep a logo uncropped, and
  `showDetails: false` to hide shortcuts without removing the hours or location.
  `cardStyle`, `cardCorners` and `spacing` change the layout. `singleColumn: true` stacks
  sections on wide screens.
- Give a block other than the header (booking, menu, form, shop…) its own image with `cover`
  alongside `props`: `{ "art": "bloom", "height": "short" }`, or `photo` with the asset id from
  `upload_image` and an optional `crop` (`x`, `y`, `zoom`). Height can be `short`, `medium` or
  `tall`. Art takes precedence over a saved photo: remove `art` to restore the photo and its crop.
  Omit `cover` when the section needs no image.
- The automatic share card follows the profile and cover unless `seo.image` is set.
  Preserve any explicit sharing image. Booking confirmations and the booking management
  page use the published page colors.
- On a `contact` block, `props.showCard: true` puts the name, role, organization and direct
  call and email buttons on the page. Keep the current visibility unless asked to change it.
- For a card PNG, direct the owner to Card tools (`/card-tools`). They can choose a cover
  and a link or offline contact QR, make an email signature, or use the cover for video
  calls. These local drafts leave the public page unchanged.
- Make it look like theirs: `upload_image` takes their logo or photos from a web address (or the
  file as base64) and returns an asset id for the header's `avatar`, an image block or the icon.
  Call and Email buttons are links with `tel:+573001234567` (E.164) or a `mailto:` address
  (one recipient; only `?subject=` and `&body=` may follow it).
- Keep block and question ids when you change them: answers and click stats follow the ids.
- Forms can also ask for a file (a photo, PDF or document) or a signature (drawn, or the typed
  name): question kinds `file` and `signature` in `edit_form`. Files are private: the team opens them from the
  response in Zixip, never from a public address, so don't promise anyone a link to them.
- Every change is a new version: `page_history` and `restore_page_version` undo one.
  `archive_page` takes a page offline without deleting it.
- PDFs are uploaded in the dashboard; reuse asset ids already on the page.
- Google reviews: a `reviews` block (`page_block_reference`) gives the page "See our reviews on
  Google" and "Leave a review" buttons (Free: 1 place, Starter: 3, Pro: 10, Business: 25). It
  needs the place's `placeId`: if the page has no reviews block yet, ask the person to add it in
  the dashboard (Pages → add block → Google reviews), where they find their business. It doesn't
  show the rating or reviews (Google's terms don't allow storing them); never type reviews into a
  text block either.

## Sharing links

- When a link is shared in WhatsApp, iMessage, Slack, X, Facebook, LinkedIn or Discord, the card
  shows what the destination says about itself, on every plan. On Pro and Business the person
  can write the link's own title, description and image in the dashboard (the link's Sharing
  section).
- "Open in app" (Starter and up, in the dashboard) makes phones open YouTube, Instagram, TikTok,
  Spotify, WhatsApp, Amazon, Google Maps, X, Facebook, LinkedIn and Telegram links in the app
  when the phone has it. Suggest it for links to those, e.g. a YouTube channel in a bio.

## Addresses and domains

- **zixip.to** holds short links and the workspace handle (`zixip.to/CODE`, `zixip.to/ana`).
  **zap.to** and **apply.to** hold premium names on paid plans. `list_domains` shows which are
  `available` and the names already held (`mine`).
- Pages live on **zixip.app** and sites on **{slug}.zixip.app**, but never hand out a page's
  zixip.app address. To share a page, point a short link at it (`create_short_link` with
  `page_id`), then give that link a name with `add_link_name` if the person wants one
  (`zap.to/ana`, `zixip.to/menu`). Names are never reused after removal: confirm the spelling.
- NFC tags from Untura partners (**nfc.zixip.to**) appear in `list_links` as links named
  “Tag B26-0007-12”, and each has a printed QR with the same code. Re-pointing one changes a
  physical tag: confirm with the person first, as with any printed QR.

**Page or website: pick by what the person needs.**

| Use       | When                                                                                                                                                                                                                                       | Tools                          |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| A page    | A responsive layout of blocks with a link in bio, a business card, a menu, a form, a shop, an event. Live in a minute, no upkeep, and it's what goes in a bio, on a QR code or in WhatsApp.                                                | `create_page`, `publish_page`  |
| A website | A full site of several pages you write in HTML, at `{slug}.zixip.app` or their own domain: they ask for a website, need several pages (services, about, gallery, contact), want their own domain, or want a business site found on Google. | `site_kit`, then `deploy_site` |

When a business asks for "a page" or "a site" and it's unclear, make their business page first:
`create_page` (profile) and `publish_page` with what they do, call and WhatsApp buttons, hours, the
area they serve, a quote or contact form and reviews. Then offer the full website as the next step.

Every plan publishes both. On Free the website lives only at `{slug}.zixip.app` (no custom
domain), each version waits a few seconds for a safety check before visitors see it, and it gets
1,000 views by people a month (`list_sites` → `views_this_month`, `views_monthly_limit`). Past
that it shows a "back soon" page until the 1st (`state` `resting`); Starter or above lifts the
limit and adds their own domain and Google Tag Manager (`set_site_tag_manager` is refused on Free).
Tell the person when their Free site is close or resting.

When the person wants more room, give them `whoami`'s `upgrade_url` (checkout for the next plan,
then back to the chat) or an add-on's `buy_url`, never the dashboard's Plan tab. Owners are also
emailed at 80% and 100% of every limit.

To build a business website, call `site_kit` first (`category` from `whoami`): it returns a designed
responsive template, the theme for that kind of business, free photos, a favicon emoji to start
from (use the business's logo when it has one) and a checklist. Set the
template's hero position to keep the photo subject in view on phones and desktops, and its Zixip
accent color to the brand for booking and checkout. Fill every
`{{…}}` with the person's real details (never invented reviews, prices or hours), then `deploy_site`.

Hosted forms use Zixip.forSite() or Zixip.attachForms(). A successful public submission returns an acknowledgement. Confirm submitted contact details before updating an existing CRM address. Private site forms require a signed-in workspace member. For a private hosted site, share its address. Each visitor signs in with their own workspace account, including on the Free plan.

## Custom domains and webhooks

- `add_custom_domain` answers with two DNS records (TXT and CNAME). Give them to the person
  exactly, then `check_custom_domain` once they're published (DNS can take a while).
  `set_custom_domain_use` makes it serve short links, a page or a site.
- `remove_custom_domain` breaks every address on that domain, printed QR codes included:
  confirm first.
- `create_webhook` sends contact details to an address: only use one the person gave you.
  Ask before `delete_webhook`.

## Team

- Only with a key made with “Claude can manage the team”. `list_team` shows members, open
  invitations and seats. `invite_member` emails the invitation (admin, editor, sales or viewer); only
  invite an address the person gave you, and confirm the role.
- `change_member_role` and `remove_member` act at once: name who and get a yes first. Owners,
  and the person you act for, can only be changed in the dashboard (`forbidden` says so).
- The person you act for gets an email about every team change you make.

## Limits

- `entitlement_required` means the plan doesn't include it. `limit_reached` means a limit was
  reached: read the message to see which, and don't retry.
- When it is the plan's limit, say so and offer `whoami`'s `upgrade_url`. When that is null, an
  Owner or Admin has to look at the plan in Zixip.
- When it is an hourly or daily limit, or one for new workspaces, say so and when to try again.
  Don't suggest an upgrade for it.
