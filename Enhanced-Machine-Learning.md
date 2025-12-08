# Enhanced Machine Learning Component
We did task 4: integrating retrieval-augmented generation into our model output. 


## Enhanced component description

Our posts, in addition to storing a picture and caption, also store the location data of where the user took the picture. We decided to have Gemini pull in information using the location data. This is done through [Grounding with Google Maps](https://ai.google.dev/gemini-api/docs/maps-grounding), a tool where Gemini can pull in information from Google Maps given a location. 

We now have a two step process for our caption generation. First, we have Gemini output a list of nearby places / locations and descriptions based on the user's current location. We then pass this information into our prompt from the previous deliverable. We have Gemini choose from the list of locations, the location that best fits the content of the image, and if applicable, the content of the user provided context. The information of the chosen location is used to inform the generation of the caption.

## Difference from the previous deliverable

While Gemini could already determine the location of an image through image analysis alone, this usually only worked if the image was of a famous landmark. In the case of more generic images, like a picture of a basketball court, the inside of a restaurant, or of a food truck outside of Hunter College, we see that the additional location data can help create better captions that name the location in place. However, Gemini can sometimes pick an incorrect location. In order to alleviate this problem, we now allow users to generate new captions repeatedly, instead of only once.
## Challenges

One major challenge that arose was that Gemini’s Grounding with Google Maps tool is not compatible with image analysis. We have to make two separate API calls to Gemini as a result, which contributes to waiting time for the user. Currently, there is no way around this.
