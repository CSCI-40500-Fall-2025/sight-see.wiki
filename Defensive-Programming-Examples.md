# ImageUpload Component (Used in CreatePostPage)

- Image Upload: ensure that only image files are accepted in file input 
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/components/CreatePost/ImageUpload.jsx#L2-L18)

# CreatePostPage

- Caption creation: allow only strings that-
   * Are between 0 and 280 characters in length
   * Doesn’t include common SQL keywords
   * Doesn’t include special symbols
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/pages/CreatePostPage.jsx#L52-L107)

- Location retrieval: Ensures that user location is successfully retrieved, else raise an exception 
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/pages/CreatePostPage.jsx#L26-L44)
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/main/frontend/src/pages/CreatePostPage.jsx#L126-L137) 

# Comment Section Component (Used in PostPage):

- Comment creation: allow only strings that-
   * Are between 1 and 140 characters in length
   * Doesn’t include common SQL keywords
   * Doesn’t include special symbols
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/components/CommentSection.jsx#L28-L84)

# Sign up/ create an account:
- Username input validation: ensure that the username has a minimum of 3 characters and can have a maximum of 40 characters. The username can only contain letters, numbers, and dashes.
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/components/UserNameInput.jsx#L19C11-L31C15)
- Email input validation: the email address must be in the correct domain (has @ and .)
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/components/EmailInput.jsx#L18-L25) 
- Password input validation:
   * Passwords must contain a minimum of 8 characters; At least one uppercase letter, and a number
   * [link](https://github.com/CSCI-40500-Fall-2025/sight-see/blob/d1f76c9567a83c900e7cf3ce4b45bc2eb1329645/frontend/src/components/PasswordInput.jsx#L21-L33)
