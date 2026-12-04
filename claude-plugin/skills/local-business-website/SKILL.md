---
name: local-business-website
description: Build a one-page website for a local business (plumber, roofer, salon, dentist, restaurant) from its Google Maps listing, with its Google reviews and its Instagram feed from SnapWidget. Use when the user wants to build, mock up or deliver a website for a local business or for a client, or wants to put a client's Google reviews on a site that they built.
---

# Local business website

You build a one-page website for a local business. The facts come from its Google Maps listing. The reviews and the Instagram posts come from SnapWidget, so the page shows new ones without a change to the site.

The work has two stages. Ask the user which one they are in:

- **Mockup:** the owner has not agreed yet. The user wants a page to show them.
- **Delivery:** the owner agreed. The page goes live on the owner's domain.

## 1. Get the facts

Ask the user for these, from the Google Maps listing of the business:

- Business name, town and country
- Type of business and list of services
- Phone number, address and opening hours
- For a mockup: 3 to 5 reviews, with the name of each reviewer

Use only what the user gives you. Never invent a service, a review, a price or a number of years in business. If a fact is missing, leave that line out.

## 2. Build the page

Use the stack of the project. In an empty folder, make a static site: `index.html` and one stylesheet.

The page has these sections, in this order:

1. **Top:** the business name, its main service and its town in one headline. One button that calls the business (`<a href="tel:...">`).
2. **Services:** each service from the list, with one line of text.
3. **Reviews:** see stage rules below.
4. **About:** what the listing says about the business. Nothing else.
5. **Find us:** address, opening hours, phone number.
6. **Last call to action:** the same call button.

Build for a phone first. The phone number is a link on every screen size.

**Reviews in a mockup:** show the 3 to 5 reviews that the user gave you, word for word, each with the name of its reviewer. Put them in one component, so that stage 3 replaces one thing.

## 3. Delivery: show the Google reviews with SnapWidget

Do this when the owner agreed. Use the `snapwidget` skill for the sign-in and the tool names. The steps:

1. `find_google_business` with the business name, the town and the 2-letter country code. Show the user the result and ask if it is the right business.
2. `add_review_source` with type `google` and the name and `place_id` from step 1. The import takes a minute or two.
3. `create_widget` with kind `review`, a name (the business name), layout `wall` and the id of the source. For a page with little room, use `carousel`.
   The first import shows every review at once, also those with 1 or 2 stars. Before the widget goes on the page, `update_widget` with settings `min_rating` 4 and `shorten` true. Tell the user that the wall shows reviews of 4 stars and up, and ask if they want a different limit. The site shows a settings change after a few minutes.
4. `create_widget` again with layout `badge`. It shows the average rating and the number of reviews. Put it near the headline.
5. `get_embed_code` for each widget. Replace the mockup reviews with the wall. Follow `references/frameworks.md` of the `snapwidget` skill for React, Next.js and the AI site builders.

New Google reviews wait for approval. Ask the user which they want:

- **The user checks each new review:** leave it as it is. `approve_pending_reviews` approves the reviews of one source.
- **New reviews show at once:** `update_review_source` with `auto_approve` true.

## 4. Delivery: add the Instagram feed

Do this for a business that posts its work on Instagram, for example a salon, a restaurant or a landscaper. Ask the user first.

1. `connect_account` with service `instagram`. The answer is an approval link.
2. Give the link to the user. The owner of the Instagram account opens it, signs in to Instagram and clicks **Allow**. The link works once, for 24 hours. The owner needs no SnapWidget account.
3. `list_accounts` shows the account when the owner is done. Then `create_widget` with layout `grid` and the id of the account.
4. `get_embed_code`, then add the feed in its own section below the reviews.

## 5. Check the page

Open the page at phone width and at desktop width. Check that:

- The call button starts a call.
- The reviews show, with the names of the reviewers.
- The feed shows the newest posts, if the page has one.
- No text on the page is a placeholder.

## 6. Each month, for the user's clients

When the user asks for the monthly check of their clients:

1. `list_review_sources`. For each source with reviews that wait, show the user the new reviews (`get_review_source`), then `approve_pending_reviews` after their yes.
2. `get_widget_stats` with days 30 for each client's widget. Give the user the views and the clicks per client, as text they can send to the owner.

## Rules

- Connect the Google reviews and the Instagram account of a business only when its owner agreed.
- Never write a review, and never change the words of one.
- Ask the user before you delete a widget, an account or a review source.
- A plan error has an upgrade link. Give the link to the user. Never pay and never change the plan yourself.
