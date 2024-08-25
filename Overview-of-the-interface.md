Below are screenshots with numbered component(s) of the interface and descriptions of what they are and a quick snippet of what it does. If the result is visual, an image included below the description.

## Managed Groups Section
This is the section that will be opened up when first opening the application. Here you can manage your groups: create new ones, add and remove items, and see general stats.

![First opening window](https://i.imgur.com/6xB7oH2.jpg)

1. **Tabbed sections.** You'll use these to get between searching comments, managing groups, and searching YouTube for content to add to groups.
2. **Settings.** This opens the settings overlay where you can customize some things, ~~sign into YouTube accounts to use for replying with~~, and maintenance of the database. To set a custom YouTube API key, follow this guide [to get your own API key](https://developers.google.com/youtube/v3/getting-started). Note: this project by default has 1 million quota allotted per day. New projects are only given 10,000 and may not fit your needs if you try creating one.

![](https://i.imgur.com/UuQYXvX.png)

3. **Select a group to manage or create a new one to manage.** Creating a group will open a modal.

![](https://i.imgur.com/sciddVC.png)

4. **Rename the selected group.** This enabled editing on the name field, press Enter or the save icon when done to save. Hit the X to cancel.

![](https://i.imgur.com/07fVKbZ.png)

5. **Refresh the group.** This is how you start downloading comments/replies and video meta in the group. The refresh is customizable to download only how much you need. Ignore videos past a certain time, only grab comment threads and replies up to _N_ API-pages of 100 per page, order comments by newest or top. Clicking the refresh button will open a modal where you can continue to start the refresh or cancel.

![Refresh modal first opened](https://i.imgur.com/meZbm1b.png)
![During a refresh](https://i.imgur.com/TXcKZnV.png)

6. **Reload group information.** This reloads the content displayed in 5, 8, and 9. This will automatically be trigger after a refresh.

7. **Delete this group entirely.** Clicking this will open a warning modal to confirm that you really want to delete the group.

![](https://i.imgur.com/GdOhbVH.png)

8. **GroupItems list.** This will be a list of channel(s), playlist(s), and/or video(s). 

9. **Group stats.** This will show you comments by week, videos published by week, and various stats about those comments and videos as shown. About videos will list the top 10 of different categories and the top 25 of commentators in about viewers. Hovering over data points in the graphs will display a popup with the data value and date range.

![](https://i.imgur.com/YAHvvLO.png)

10. **Manually add or remove item(s) to the group.** 

![Add item modal](https://i.imgur.com/lpgSZEQ.png)
![Remove item(s) modal](https://i.imgur.com/W4fu1ym.png)
![Remove all modal](https://i.imgur.com/zkjqAhH.png)

## Search Comments Section
This section allows you to search and list comments from what you've downloaded in the Manage Groups section.

![](https://i.imgur.com/8UzY9Po.png)

1. **Video context sidebar.** When you click on a comment, this context section will load the video thumbnail, views, likes, dislikes, description, and video author. Note: 11 will collapse/expand this section. You can click on the author profile icon or video thumbnail to open them respectively in your browser.

2. **Comments list.** This list is determined by your search criteria in 3, 4, 5(, and 9/10).

**Context menu** Right clicking in the comments list will bring up actions for selected comment(s). They all do as described.

![](https://i.imgur.com/QMislWC.png)

**Manage tags** Choosing the manage tags context menu option will bring up this modal to add and remove tags on selected comment(s).

![](https://i.imgur.com/jpk4YGg.png)

3. **Select the group and it's group items.**

4. **Select a video.** This opens a modal that allows you to search and select a specific video the list comments from.

![](https://i.imgur.com/BQxLJB4.png)

5. **Comment search criteria.**

6. **Comment author.** You can click this to open the comment author's profile in your browser.

7. **Show more ~~/ Reply~~.** This opens the comment modal. Show more opens the collapsed version, ~~Reply in the expanded form. When signed into an account, the Reply section allows you to select and account and even open your comment in the browser when sent.~~

![](https://i.imgur.com/c4tNHqA.png)

8. **View comment thread.** This will list the parent comment and all replies under it in the comments list (2). This will also change the bottom to have a 'Back to Results' button to go back where you came from.

![](https://i.imgur.com/QIlISWE.png)

9. **Pagination controls.** Go to the first page, back a page, forward a page, to the last page.

10. **Custom page.** Click in this field and enter a number between 1 and the max page count to the right of it. This is easier to get anywhere in the results list.

11. **Context sidebar toggle.** Collapses and expands the video context sidebar.

12. **Query sidebar toggle.** Collapses and expands the query sidebar.

13. **Export Results.** Allows you to export content to more readily usable formats, CSV or JSON. There is also an option to export comments in a single file (default) or separated by video.

![Export modal](https://i.imgur.com/xCtoUv6.png)

## Search YouTube Section
This section lets you search YouTube for content to add to groups. An in-app solution to quickly add content instead of having to search YouTube manually and copying URLs.

![](https://i.imgur.com/layvcCO.jpg)

1. **Search type.** Search YouTube normally or by location. Location gives you coordinate, distance, and a geolocation button in the query section (2).

![](https://i.imgur.com/we77mt4.png)

2. **Query section.** Search YouTube like you would normally.

3. **Videos list.** Results from your video search. Select as many as you need and click (4) to add your selected videos, playlists, or channels as group items to an existing group or new group.

4. **Add selected to a group.** Either add your items as group items to an existing group or create a new one to add them to.

![](https://i.imgur.com/pX5zDtU.png)

5. **Clear results list.** This clears the list of (3).

6. **List the next page of video results.** This will infinitely add to the bottom of the list of (3).