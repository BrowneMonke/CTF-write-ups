# The Brochure - Solution

The challenge provides a downloadable zipped image of a brochure containing clues to the flag. It also provides the challengers with the following checklist:
- Analyze the image for embedded clues
- Apply OSINT techniques
- Locate the hidden social media account
- Submit the flag

### 1. Image Analysis
Upon reading that I had to "analyze" the provided image, I immediately tried to examine the hidden details with the ```exiftool``` and ```strings``` commands. After a lot of needless struggle, I realized that the only analysis required was to simply read the brochure!

In the brochure, there were a few clearly highlighted words - trail, Instagram, concierge and Vera (the concierge's name).

Assuming these to be the clues, I proceeded to perform some OSINT.

### 2. OSINT
Using my OSINT Instagram account, I looked up the hotel's name and found an account named ```thebytelotusresort```. There was nothing suspicious on the page itself. However, this account was following only 1 user, Vera the concierge!

I checked out Vera's profile and found a ```base64``` encoded string posted in 3 parts.

### 3. The flag
Upon decoding the base64 string with the command ```echo "VEhNe1YzckBzX2FDQzB1bnRfaDRzX2IzM25fZjB1bmQhfQ==" | base64 -d```, the flag is revealed:
\
```THM{V3r@s_aCC0unt_h4s_b33n_f0und!}```