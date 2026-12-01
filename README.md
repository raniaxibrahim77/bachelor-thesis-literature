# PurrfectFit: A Web-Based Platform for Pet sitting Services
For my bachelor thesis, I am developing a web platform using Java Spring and Angular to help pet owners find suitable and trustworthy sitters. The application recommends sitters based on the pet's needs—such as size, temperament, and any medical conditions—as well as each sitter's experience, availability, location, and reviews. It also includes a profile verification system and a trust score for each sitter. For pet matching, the platform uses a recommender system so that every owner receives suitable sitter suggestions for their pet.

## Repository Contents
* `papers/` – Collected literature in PDF format.
* `references.bib` – BibTeX bibliography for all sources.

## Literature Notes
### 1. A Deep Learning–Based Framework For Evaluating And Recommending Pet Service Selection
- **Authors & Venue:** Chan-Sheng Kuo, Kuan-Yu Chu, Yi-Ting Lin — *International Journal of Business & Management Studies*
- **Relevant information:**
  - Documents that pet owners often rely on fragmented information and subjective judgment when choosing care providers, which supports the problem motivation and related work for PurrfectFit.
  - Combines official pet-business licensing data, consumer reviews, and key owner decision factors in an RNN model to generate ranked recommendations, which can help with profile verification and reviews for sitter matching and trust scoring.

### 2. A survey of trust and reputation systems for online service provision
- **Authors & Venue:** Audun Jøsang, Roslan Ismail, Colin Boyd — *Decision Support Systems*
- **Relevant information:**
  - Explains how aggregating post-transaction ratings into a trust or reputation score helps users decide whether to rely on a service provider.
  - Overviews methods for computing trust measures and shows how reputation systems encourage reliable behavior.
  - This paper is relevant because it supports PurrfectFit's post-booking review system and sitter trust score and with how the app calculates and updates those scores.

### 3. BAROMETRUL Informat.ro – INSCOP Research, Ediția a III-a: Animale de companie
- **Authors & Venue:** INSCOP Research — *Barometrul Informat.ro (September 2025)*
- **Relevant information:**
  - This report is relevant because it provides national statistics on pet ownership in Romania to support the real-world demand for PurrfectFit in the introduction and problem motivation sections.

### 4. Content-based Recommender Systems: State of the Art and Trends
- **Authors & Venue:** Pasquale Lops, Marco De Gemmis, Giovanni Semeraro — *Recommender Systems Handbook*
- **Relevant information:**
  - Explains how content-based recommender systems match user profile attributes with item attributes to generate personalized suggestions.
  - This chapter is relevant because it provides the foundation for PurrfectFit's pet-to-sitter matching engine, which pairs a pet's specific needs with a sitter's skills and profile attributes.

### 5. Design and Implementation of Pet Recommendation System based on Machine Learning
- **Authors & Venue:** HuiYang Li, Yu Zhou, ZhiHui Li — *2024 IEEE 7th Information Technology, Networking, Electronic and Automation Control Conference (ITNEC)*
- **Relevant information:**
  - Develops a pet recommendation web platform using Java Spring Boot, Vue, and k-means clustering based on pet behavioral features.
  - This paper is relevant because it demonstrates a similar Spring Boot full-stack architecture in the pet domain.

### 6. FluffyHome : Find a pet-sitter for free
- **Authors & Venue:** Chendi Zhang — *Master's Project Report, Oregon State University (2020)*
- **Relevant information:**
  - Presents a pet-sitting web application and highlights the limitations of existing pet care options in terms of time, cost, and convenience.
  - The concept is very similar to PurrfectFit and it helps with the introduction and problem motivation.

### 7. Hybrid Recommender Systems: Survey and Experiments
- **Authors & Venue:** Robin Burke — *User Modeling and User-Adapted Interaction (2002)*
- **Relevant information:**
  - Provides general background on recommender systems, explaining how they narrow down large sets of options and comparing techniques such as content-based, collaborative, and knowledge-based filtering.
  - Shows how combining different recommendation methods into a hybrid approach improves suggestion quality, which is an interesting idea that I want to explore for PurrfectFit.

### 8. Owners as a secure base for their dogs
- **Authors & Venue:** Chiara Mariti, Eva Ricci, Marcella Zilocchi, Angelo Gazzano — *Behaviour (2013)*
- **Relevant information:**
  - Demonstrates through behavioral testing that dogs form a strong attachment bond with their owners and show signs of distress during separation.
  - This paper is relevant because it shows that having the right provider matters for the pet.

### 9. Pal: Building Trust in High Stakes Service Provider Relationships
- **Authors & Venue:** Belinda Chang — *Master's Thesis, Rochester Institute of Technology (2020)*
- **Relevant information:**
  - Examines why basic background checks and standard star ratings on existing pet-care platforms (such as Rover and Wag) often fail to prevent negative incidents in high-stakes pet sitting.
  - Shows that building digital trust requires clearer, more personalized provider credibility information rather than relying on generic ratings alone.
  - This thesis is relevant because it supports PurrfectFit's problem motivation and helps with designing the profile verification system and trust score.

### 10. Pet Hero: A Content-Based Recommendation System for Pet Care Services
- **Authors & Venue:** Zurah Abu, Nor Azida Mohamed Noh, Nurbaity Sabri, Muhammad Fareez Rashdan, Azmi Aminordin, Farah ‘Aliya Jasmin — *2026 7th International Conference on Artificial Intelligence and Data Sciences (AiDAS)*
- **Relevant information:**
  - Uses a content-based recommendation model (TF-IDF and cosine similarity) to match pet owners' needs and preferences with pet-sitting providers.
  - This paper is relevant because it is similar to PurrfectFit's matching goal and I can see the results from that specific approach.

### 11. Reciprocal Recommendation: Matching Users with the Right Users
- **Authors & Venue:** Iván Palomares — *Proceedings of the 43rd International ACM SIGIR Conference on Research and Development in Information Retrieval (2020)*
- **Relevant information:**
  - Explains reciprocal recommender systems, which match users with each other by evaluating two-sided preferences and mutual compatibility rather than one-way item selection.
  - The paper helps give useful ideas for designing the matching algorithm.

### 12. Recommender Systems
- **Authors & Venue:** Vikas Sindhwani, Prem Melville — *Encyclopedia of Machine Learning (2010)*
- **Relevant information:**
  - Defines recommender systems and the main approaches: collaborative filtering (using historical interactions), content-based filtering (using profile attributes), and hybrid techniques.
  - This chapter is relevant because it provides foundational research and terminology for PurrfectFit's recommender system.

### 13. Recommending people to people: the nature of reciprocal recommenders with a case study in online dating
- **Authors & Venue:** Luiz Pizzato, Tomasz Rej, Joshua Akehurst, Irena Koprinska, et al. — *User Modeling and User-Adapted Interaction (2012)*
- **Relevant information:**
  - Introduces people-to-people (reciprocal) recommender systems and shows through a content-based case study that accounting for mutual compatibility significantly increases successful connections compared to one-way recommendations.

### 14. Reputation Systems: Facilitating Trust in Internet Interactions
- **Authors & Venue:** Paul Resnick, Richard Zeckhauser, Eric Friedman, Ko Kuwabara — *Communications of the ACM (2000)*
- **Relevant information:**
  - Explains how online reputation systems collect past feedback to help strangers know whom to trust, and points out issues like new users having no ratings and people avoiding negative reviews.
  - This paper is relevant because it supports PurrfectFit's review system and shows why new sitters also need profile verification to build trust.

### 15. Spring in Action
- **Authors & Venue:** Craig Walls — *Manning Publications, 5th Edition (2019)*
- **Relevant information:**
  - Covers building backend web applications with Spring Boot, including REST APIs, database persistence with Spring Data, and application security.
  - This book is relevant as a technical reference for designing and implementing Java Spring Boot backend.

### 16. Trust and reputation in the sharing economy: The role of personal photos in Airbnb
- **Authors & Venue:** Eyal Ert, Aliza Fleischer, Nathan Magen — *Tourism Management (2016)*
- **Relevant information:**
  - Shows that on peer-to-peer platforms like Airbnb, users judge a provider's trustworthiness largely from their profile photo, which strongly influences booking choices alongside online review scores.
  - This paper is relevant because it supports requiring verified profile photos and detailed sitter profiles in PurrfectFit rather than relying on ratings alone.
