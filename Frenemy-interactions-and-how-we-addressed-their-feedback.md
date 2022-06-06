## Developer Reviewer
- Deprecated Issue? What then?
- They suggest making a new column “Deprecated” or make a note in the issue to make it more apparent that it’s a non-issue now (and that it’s not necessarily “Done”) 

> There is now a tag in GitHub for issues that are deprecated

- All config files into one folder? (Not a huge issue, good if we have time)


- Add the difficulty number on the issue as a tag (instead of a note inside the issue)
- Then members can filter by difficulty


- Defer download —> Set up website first and then fill up the grid as you get it
- Better and easier idea: Get enough just for the home page and then download the rest in the background
- Fall back if db fails? 
- Let’s see if we can fall back to one of the scrapped json files?


- Clean up docs branches
- Maybe once the pr is merged, go ahead and delete that pr docs branch since it’s no longer required
> docs branches will now be manually deleted when a PR is merged.

- Could make a workflow for that
> Looking into creating a github actions workflow for this, will complete if we have time.

- Look into minification
- A bit tricky and also quite minor since we’re just vanilla, so it’s not a major recommendation


- Small issue with html files
- Seems like the <br> lines are used for styling. Might be better to use css for styling instead of html tags


- Use of web components
- Professor recommended that it’s either all-in or not-at-all with web components, but we have a mix of them so it’s like partially semantic in that regard

## End User Reviewer
- Text on some buttons overflow (when edit/create recipe, the add/delete ingredients text on the buttons will overflow)
> this is fixed!
- Popups at the top made them feel like it was an error with the website as opposed to an error with their personal input
-  Dialog boxes maybe? (Instead of window prompts cuz that’s a bit aggressive lol)
> fixed both issues by using a dialog popup!
- Also, more descriptive error dialogs would be useful for the user
> changed the error messages to be nicer and more descriptive
- Not very apparent that you can EITHER import a recipe OR create a recipe manually 
> added some UI cues to indicate this is an either-or relationship
- Weird that it’s okay to leave fields blank when importing a recipe but creating a recipe requires every field?
> all fields are not required anymore -- some fields can be empty
- Maybe we can have some fields as optional (like the summary)
> all fields are not required anymore -- some fields can be empty
- Pretty large search bar padding
- Unsure if it’s more natural to have it in the nav bar or on the screen…we should play around with that
> addressed both of the above by moving the search bar into the navbar!
- Seems odd that there is a scroll bar on some recipe cards
- Maybe look to make cards bigger or fonts smaller on the cards
- Nice fonts :)
