We are going to create a new outfit pack for Sayori. For this example, we will use these Sayori sprites: https://www.reddit.com/r/DDLCMods/comments/19cc4jq/commission_made_by_zachattack92217_free_use/

1) First, obviously, you need to [install DDDG packer](How-to-install-dddg-packer), then open it.

2) Download and unpack the sprite pack from: https://www.reddit.com/r/DDLCMods/comments/19cc4jq/commission_made_by_zachattack92217_free_use/

3) In the packer, click on "Create empty pack"

4) Fill out the data for the new pack.

![The filled out create new pack page. The name is set as "Dark Sayori", the pack creator as "edave64", the artist as "lecraftx9" and the pack id as "dark_sayori.lecraftx9.edave64"](https://github.com/edave64/dddg-packer/assets/361185/f7178aa9-5179-457f-bc41-6466d2264bdf)

5) We need to tell the packer which packs we want to extend. Click on "Add dependency". In the window that opens, select "dddg.buildin.sayori", then click the "Add dependency" button in the window.

![The pack screen with the "Add dependency" window open and "dddg.buildin.sayori" selected](https://github.com/edave64/dddg-packer/assets/361185/830d19ba-3646-4423-b7c3-08528614363e)

6) In the tree on the right, an "Extend Sayori" should have appeared. Before pressing that, we need to add the images we want to use first. Click the "Open folder in explorer" button. Your file manager should open with the folder of the content pack open. Copy the images we have downloaded early into this folder, then return to the packer.

![Finder with the content pack folder open. It contains the index.json and repo.json, as well as several images we copied into it](https://github.com/edave64/dddg-packer/assets/361185/0e089375-311c-432a-bdef-8f6ba1204eb6)

7) Now click "Extend Sayori" in the menu on the right.

![The character extension screen](https://github.com/edave64/dddg-packer/assets/361185/d628942e-7500-41ee-9429-d864f8215afd)

8) We don't actually want to extend any existing style of Sayori's, but add our own. Click on "Add style group". In the screen that opens, set the id to "dark" (Or any other valid id. Technically, you can also just keep the one packer auto-generates, but a non-speaking name can get confusing later)

![The style group screen with the ID "dark" set](https://github.com/edave64/dddg-packer/assets/361185/7c673c47-5add-4eaf-9abe-df11d192dcb5)

9) Click on the "default" Style. Since our outfit doesn't have any configuration like eye color and hair style some other characters have, we don't have to worry about anything else on that screen.

![The page of the default style of the dark style group](https://github.com/edave64/dddg-packer/assets/361185/0b07f8c6-955c-4fac-a697-3072a0ec7fbc)

10) Click "Create pose" in the menu.

11) Click the "Create Left pose position" button.

![Our new pose with the left position created](https://github.com/edave64/dddg-packer/assets/361185/fa2cca23-6614-412e-bf67-d5c23c35f938)

12) Click "Add variation". In the dialog that opens, select "1l.png" and "2l.png", as those are our "Left" images. Then click "confirm".

![Selecting the files "1l.png" and "2l.png"](https://github.com/edave64/dddg-packer/assets/361185/bb2ac560-b65c-4a32-a415-4bb133a3fb46)

13) Do the same with "Create Right pose position" and the images "1r.png" and "2r.png".

13) Do the same again with "Create Variant pose position" and the image "E.png".

![The pose should look something like this.](https://github.com/edave64/dddg-packer/assets/361185/6290a159-e8ee-4ff2-b968-393f14b38d5a)

14) Our pose doesn't have a fixed expression but can use all forward-looking heads from the regular Sayori character. Click on the "Head groups" drop-down and select "dddg.buildin.sayori:straight".

![The pose with the head group selected](https://github.com/edave64/dddg-packer/assets/361185/431e61ca-41f0-4d4b-92f2-ee898cc61977)

15) This is a good point to press "Save changes" at the bottom. Just so we don't accidentally lose anything.

16) We also want to add a leaning pose to, so lets go "Back to style" in the menu, then click "Create pose" again.

17) In the new pose, click "Create Variant pose position", and in the same way in step 12 add "3a.png", "3b.png", "3c.png" and "3d.png".

![The finished pose 2](https://github.com/edave64/dddg-packer/assets/361185/8f7cc548-5328-495a-93c6-e1ea5a7d8f4a)

18) Since these sprites do contain a head, we do not add any Head group to it. With some image editing, you can remove the head from the sprites and fit the "dddg.buildin.sayori:sideways" heads to it, but this is beyond the scope of this tutorial.

19) Save again.

20) Return to the main page of your content pack by clicking the Content pack name ("dark_sayori.lecraftx9.edave64" in our examples) in the very top of the application, the second item in the list. This brings you back to the Pack page. Alternatively you can keep pressing "Back to" in the menu until you are there if you really want to.

![Back to the main screen](https://github.com/edave64/dddg-packer/assets/361185/e8d798d3-8fe5-4ff7-9756-5ce380acc2da)

21) Let's fill out the missing fields. Enter the reddit link from above into the "Source" field, and write whatever you want into the description field.

![The rest of the fields filled in. The description in the image is set as "Liquorice flavored cinnamon bun"](https://github.com/edave64/dddg-packer/assets/361185/6855b774-e745-452a-a6e5-8f1c0ce50511)

22) For the preview image, click on "Add image", then the "..." button next to the "Image path" field. In the window that opens, select "3a.png", or any other of the 3-images, since they have a head and so are good to present the pack. Then click confirm.

![The file selector](https://github.com/edave64/dddg-packer/assets/361185/04532dfb-e559-4148-a8ca-46a6b9a8ce66)

23) Press save changes.

![The finished pack](https://github.com/edave64/dddg-packer/assets/361185/04524c9a-b118-41f9-99b2-c2bb859bf50e)

24) Open DDDG Desktop version.

25) Add Sayori to the scene.

26) Select Sayori, click on "Style" and then "Search in content packs"

27) In that list, the content pack we made should now be available with the status "Installed".

!["Dark Sayori" is at the top of the list](https://github.com/edave64/dddg-packer/assets/361185/a5ff8ab3-3533-4cbf-94f9-71d617a80ed4)

28) Select it, then click "Activate". (WARNING: Clicking "Remove locally" will mark your content pack for deletion! If you happen to click it accidentally, keep the DDDG open. It only actually deletes packs you restart it. Go into the content pack folder and look for a file called ".incomplete". This file marks the pack for deletion. Delete the ".incomplete" file and DDDG won't delete the pack. Remember also to keep backups)

![Dark Sayori activated](https://github.com/edave64/dddg-packer/assets/361185/402c791b-30ac-45d2-a30e-948bbd29d4dd)

29) Leave that dialog. At the end of Sayori's style list, select the new style.

30) Have fun :)

![A finished dialog with the new pack](https://github.com/edave64/dddg-packer/assets/361185/7dc3d0b1-585e-4094-829c-a637a27d56a5)


