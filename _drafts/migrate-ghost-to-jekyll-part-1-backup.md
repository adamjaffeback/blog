---
layout: post
class: 'post-template'
subclass: 'post'
title: "Part 1: The Backup | Migrate Your Ghost Blog to Jekyll"
date: "2026-11-30 00:00:00 -0700"
cover: "/assets/images/2026/10/ghost-banner.jpg"
slug: "part-1-ghost-to-jekyll"
description: "How to back up before migrating a Ghost Blog to Jekyll"
meta_title: "Part 1: The Backup | Migrate Your Ghost Blog to Jekyll"
---

You're committed. You want to do this. You want off Ghost.

Don't go deleting stuff. You're not _that_ ready.

First, we need to create a backup.

# Backup Checklist

Completing the steps below took me about 20 minutes with old logins and 2FA. At the end of the process, here's what you should have saved locally.

- Ghost JSON
- Link structure
- List of itegratraions
- Media assets
- DNS settings

In the rest of the post, I'll share step-by-step instructions for how to find these items.

# Ghost Admin Panel

There are a few steps you'll need to take in your Ghost admin panel. This can be accessed by yourURL.com/ghost and logging in.

## 1. Content Export

Navigate to Settings => Labs => Export

This will generate a Ghost JSON file with all of your posts.

## 2. Link Structure

Navigate to Settings => General. Search around for Permalinks

Write down the exact pattern you use.

## 3. List Integrations

Did you use any integrations that you want to keep in your new blog? A commenting platform? Newsletter signup? Maybe you added website analytics.

Write down those providers so you can assess whether you want to migrate them later.

# Media Assets

This is really going to depend on where you hosted your Ghost blog. Mine was on Azure Kudu.

1. Log in to Azure
2. Find your app name for the blog
3. Go to https://<your-app-name>.scm.azurewebsites.net
4. Click Debug console => CMD
5. Navigate to `site/wwwwroot/content/images`. You may have to look around for the right folder.
6. At the top of the file browser, zip download

Once the files are downloaded, unzip it locally to make sure all of your content and the folder structure looks how it did in Azure.

Poke around the rest of Kudu to download anything else you think you might need related to your blog.

# DNS Settings

If you have a custom domain, log in to your domain provider.

Write down
- A records
- CNAME
- TXT records
- MX records

My domain was hosted on Azure, but I'll move to a new domain on Namecheap.

# Conclusion

Go back up to the backup checklist at the top. Confirm you have everything.

Now load that all into the cloud somewhere so you have a second copy.
