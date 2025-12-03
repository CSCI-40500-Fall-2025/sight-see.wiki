How to reach the Create Post in Our App:

1. [Navigate to our deployment](https://sight-see.vercel.app/)
2. Get past the Sign Up page by Clicking on **Sign Up** on the landing page, and then **Sign Up** again on the Sign Up page.
3. Once on the page with the map, click the profile image on the upper corner, and then in the menu that pops up, click **Create New Post**
4. Take a picture / Upload an image by clicking **Choose File**
5. Once uploaded, under the image preview in the _Choose a Caption Type_ dropdown, choose **Generate a caption**

# ML Component Description


When creating a new post, users take a picture / choose an image to upload. Users have the ability to add a caption to the image, describing what is in it or what happened in the image. Users can enter a caption manually, or query a LLM model (Google Gemini) to create a caption for them. If the user decides to generate a caption, they have an option to choose a desired mood for the caption and provide context about the image.


We choose a Google Gemini model (gemini-2.5-flash-lite) for our caption generation because they have image understanding. Our prompt for the model asks first for Gemini to understand what is in the picture. Then, we ask it to create a social media style caption for the image, making sure that it aligns with the mood that the user specified, if any, and incorporating the user provided context into the caption. Gemini returns only returns the generated caption, and we allow the user to edit the caption once it is edited.


# ML Component Integration
Since we already have a page for users to create image posts, with the ability to write small captions for their images, it was logical to add a generative component to this feature.






# Challenges
We rely on the free tier for Gemini models, and as such we have to balance the ability of a model’s image understanding capabilities with their rate limits. We chose the model we did (gemini-2.5-flash-lite) because it had a nice balance between the two aspects.


Another problem came in the fact that the Google Gemini API does not accept direct image uploads. The API accepts a public URL to an image, or an image encoded in base64. While our cloud storage provider does allow for the creation of public links to files once they are uploaded, a problem arises in the fact that a user can upload a file, request a caption generation, and then cancel the posting process. The image is now in our cloud storage taking up unnecessary space. We settled for encoding the image in base64, which comes with its own issues, such as the converted image taking up more memory.


# Self Assessment
If the image provided by the user is a landmark, the Gemini model is usually able to detect what landmark it is, and is able to generate a caption based on that landmark. If it is not a picture of a landmark, then the Gemini model detects what objects are in the image, and attempts to write a caption based on what it sees. 


If a user does not provide context for the image, then usually a generic caption is the output. If context is provided, then the results are mixed: sometimes the context is used in combination with what the Gemini model understands in the image, and other times it feels like the context overpowers what is actually happening in the image. We allow users to edit the output because of these concerns. 


Another problem stems from the output usually containing hashtags. While our prompt does state for output to be a social media caption, where hashtags are prevalent, we do not have a system for hashtags in our app.


# Plans to Enhance the ML Component


Once more powerful Gemini models have more adequate rate limits for our use case, we could easily migrate to such a model. We could also refine our prompt in order to eliminate some of the problems above, such as the prevalence of hashtags in outputs. Other problems are more tricky, such as dictating the balance between what the model sees in the image, versus the context it is provided. 
