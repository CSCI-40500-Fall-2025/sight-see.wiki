# Enhanced Machine Learning Component
We did task 4: integrating retrieval-augmented generation into our model output. 


## Enhanced component description

Our posts, in addition to storing a picture and caption, also store the location data of where the user took the picture. We decided to have Gemini pull in information using the location data. This is done through [Grounding with Google Maps](https://ai.google.dev/gemini-api/docs/maps-grounding), a tool where Gemini can pull in information from Google Maps given a location. 

We now have a two step process for our caption generation. First, we have Gemini output a list of nearby places / locations and descriptions based on the user's current location. We then pass this information into our prompt from the previous deliverable. We have Gemini choose from the list of locations, the location that best fits the content of the image, and if applicable, the content of the user provided context. The information of the chosen location is used to inform the generation of the caption.

## Difference from the previous deliverable

While Gemini could already determine the location of an image through image analysis alone, this usually only worked if the image was of a famous landmark. In the case of more generic images, like a picture of a basketball court, the inside of a restaurant, or of a food truck outside of Hunter College, we see that the additional location data can help create better captions that name the location in place. However, Gemini can sometimes pick an incorrect location. In order to alleviate this problem, we now allow users to generate new captions repeatedly, instead of only once.

## Challenges
One major challenge that arose was that Gemini’s Grounding with Google Maps tool is not compatible with image analysis. We have to make two separate API calls to Gemini as a result, which contributes to waiting time for the user. Currently, there is no way around this.

## Links to code
[Link to the API call to receive current location data (includes our prompt)](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/78e1f7de56127bacfe3ee1cc9ce68280419d6675/frontend/src/components/CreatePost/CaptionForm.jsx#L63-L136)

[Link to the overall caption generation. Showcases our two API calls to `gemini-2.5-flash-lite`](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/78e1f7de56127bacfe3ee1cc9ce68280419d6675/frontend/src/components/CreatePost/CaptionForm.jsx#L213-L227)

## Examples of caption generation
This image was set with coordinates of a basketball in Brooklyn
<br/>
<img width="441" height="721" alt="Screenshot 2025-12-09 at 9 51 09 PM" src="https://github.com/user-attachments/assets/76f72770-2ed0-4987-9854-ed03c09229f5" />

<br/>
This image was set with coordinates of a hot dog cart somewhere in Manhattan
<br/>
<img width="448" height="829" alt="Screenshot 2025-12-09 at 9 56 49 PM" src="https://github.com/user-attachments/assets/43a32757-abeb-415d-9398-cd28fa396076" />

<br/>
<br/>
This image was set with coordinates of Madison Square Garden
<br/>
<img width="463" height="669" alt="Screenshot 2025-12-09 at 10 01 47 PM" src="https://github.com/user-attachments/assets/5a2ca619-d5cc-4f96-ab44-01639d4b9db3" />

<br/>
<br/>
Generating a new caption for the previous image
<br/>
<img width="463" height="669" alt="Screenshot 2025-12-09 at 10 03 18 PM" src="https://github.com/user-attachments/assets/9ef5031d-a4c2-4378-bada-375ff1c7c678" />

<br/>
<br/>
This image was set with a location of a coffee shop near the High Line, not the location of the High Line itself
<br/>
<img width="480" height="734" alt="Screenshot 2025-12-09 at 10 06 57 PM" src="https://github.com/user-attachments/assets/13d6e5b7-96b2-49c3-9912-9cd383ee95b7" />

<br/>
<br/>
This image was set with the location of the World Trade Center subway stop, an 11 minute walk away from the Charging Bull.
<br/>
<img width="480" height="771" alt="Screenshot 2025-12-09 at 10 12 40 PM" src="https://github.com/user-attachments/assets/8dc6ea90-6cf2-4b9e-863b-4b210e7aac8a" />

<br/>
<br/>
This image was set with the location of a Sbarro pizza location in Manhattan
<br/>
<img width="416" height="686" alt="Screenshot 2025-12-09 at 10 23 40 PM" src="https://github.com/user-attachments/assets/87f852fc-d014-4da1-a0eb-2353ee4d1274" />
