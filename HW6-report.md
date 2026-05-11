## Q1. Finding a Substitute User

### Process

To identify a “substitute user,” I first loaded the MovieLens dataset, including both user ratings (`u.data`) and user demographic information (`u.user`). 

I defined a personal profile based on age, gender, and occupation. Then, I computed a similarity score between my profile and each user in the dataset. The similarity score was calculated using:

- Smaller age differences increasing similarity  
- Matching gender adding to the score  
- Matching occupation adding to the score  

All users were ranked based on this similarity score, and the top 3 most similar users were selected.

---

### Top 3 Similar Users

The three users most similar to me were:

- User 49  
- User 477  
- User 159  

---

### Favorite and Least Favorite Movies

#### User 49
**Top 3 (Favorite):**
- Ed Wood (1994) — 5.0  
- The Young Poisoner’s Handbook (1995) — 5.0  
- Monty Python and the Holy Grail (1974) — 5.0  

**Bottom 3 (Least Favorite):**
- Air Force One (1997) — 1.0  
- Independence Day (1996) — 1.0  
- GoldenEye (1995) — 1.0  

---

#### User 477
**Top 3 (Favorite):**
- One Fine Day (1996) — 5.0  
- Strictly Ballroom (1992) — 5.0  
- Sleepless in Seattle (1993) — 5.0  

**Bottom 3 (Least Favorite):**
- It Could Happen to You (1994) — 4.0  
- Pretty Woman (1990) — 4.0  
- Broken Arrow (1996) — 4.0  

---

#### User 159
**Top 3 (Favorite):**
- Grumpier Old Men (1995) — 5.0  
- The Godfather (1972) — 5.0  
- Grease (1978) — 5.0  

**Bottom 3 (Least Favorite):**
- Spawn (1997) — 1.0  
- That Thing You Do! (1996) — 1.0  
- Gone Fishin’ (1997) — 1.0  

---

### Choosing a Substitute User

Based on the movie preferences, I selected **User 159** as the best substitute for myself. This user has a mix of well-known and diverse films among their top-rated movies,
such as *The Godfather* and *Grease*, which better aligns with my general movie interests.

While some preferences may not perfectly match, User 159 provides the closest overall representation of my taste compared to the other candidates.

---

### Conclusion

By combining demographic similarity and movie preferences, I identified a substitute user that best represents my likely viewing habits. This substitute user will be used in the following questions to generate recommendations and analyze similarities.

## Q2. Finding Correlated Users

### Process

To find users who rate movies similarly to the substitute user (User 159), I used functions from `recommendations.py`, specifically `topMatches()` with the Pearson correlation coefficient (`sim_pearson`).

The Pearson correlation measures how closely two users’ ratings align. A value close to **1** means very similar preferences, while a value close to **-1** indicates opposite preferences.

I computed:
- The **top 5 most correlated users** (highest similarity scores)
- The **bottom 5 least correlated users** (most negative similarity scores)

---

### Results

**Top 5 Most Correlated Users:**
- User 604 — 1.0  
- User 713 — 1.0  
- User 914 — 1.0  
- User 80 — 1.0  
- User 237 — 1.0  

**Bottom 5 Least Correlated Users:**
- User 866 — -1.0  
- User 780 — -1.0  
- User 641 — -1.0  
- User 584 — -1.0  
- User 469 — -1.0  

---

### Explanation of Functions

- `topMatches(prefs, person, n, similarity)`  
  This function compares a given user to all other users in the dataset using a similarity metric (in this case, Pearson correlation). It returns the top `n` users with the highest similarity scores.

- `sim_pearson(prefs, p1, p2)`  
  This function calculates the Pearson correlation coefficient between two users based on their shared movie ratings. It measures how similarly the two users rate the same movies.

---

### Observations

- Several users have a perfect positive correlation (1.0), meaning their ratings match very closely with the substitute user.
- Similarly, several users have a perfect negative correlation (-1.0), indicating completely opposite preferences.
- This shows that the dataset contains users with both very similar and very different tastes, which is useful for generating meaningful recommendations.
- The presence of multiple users with perfect correlation (1.0 and -1.0) suggests that many users share very few overlapping ratings. When overlap is limited, the Pearson correlation can produce extreme values.
- This indicates that the dataset is relatively sparse, which can affect the reliability of similarity calculations.

---

### Conclusion

By identifying users with high positive correlation, we can use their preferences to recommend movies to the substitute user. Conversely, users with negative correlation help identify movies the substitute user is likely to dislike.

## Q3. Movie Recommendations for the Substitute User

### Process

To generate movie recommendations for the substitute user (User 159), I used the `getRecommendations()` function from `recommendations.py`.

This function works by:
- Comparing the substitute user’s ratings with other users using a similarity metric (Pearson correlation)
- Giving more weight to users with higher similarity scores
- Recommending movies that similar users liked but the substitute user has not yet seen
- Producing a ranked list of predicted ratings

---

### Results

**Top 5 Recommended Movies:**
- Tough and Deadly (1995) — 5.0  
- Star Kid (1997) — 5.0  
- Someone Else's America (1995) — 5.0  
- Prefontaine (1997) — 5.0  
- A Great Day in Harlem (1994) — 5.0  

**Bottom 5 Recommended Movies:**
- Amityville: Dollhouse (1996) — 1.0  
- Amityville: A New Generation (1993) — 1.0  
- Amityville 1992: It's About Time (1992) — 1.0  
- American Strays (1996) — 1.0  
- 3 Ninjas: High Noon At Mega Mountain (1998) — 1.0  

---

### Explanation of Function

- `getRecommendations(prefs, person)`  
  This function calculates predicted ratings for movies the user has not seen. It uses weighted averages of ratings from other users, where weights are based on similarity scores. Movies with higher predicted ratings are considered better recommendations.

---

### Observations

- The predicted ratings are mostly extreme values (5.0 and 1.0), which is due to the sparsity of the dataset and the presence of highly correlated users.
- Because many users have limited overlap in ratings, the recommendation system tends to produce less nuanced predictions.
- This shows that while the system can distinguish between strongly liked and disliked movies, it may lack precision in ranking moderately preferred films.

---

### Conclusion

The recommendation system successfully identifies movies the substitute user is likely to enjoy and avoid by leveraging similarities in user preferences. This demonstrates how collaborative filtering can be used to generate personalized recommendations based on shared behavior across users.

## Q4. Item-Based Movie Similarity

### Process

For this question, I used item-based collaborative filtering to compare movies instead of users. I selected one favorite movie and one least favorite movie based on my personal preferences:

- Favorite movie: *Pretty Woman (1990)*  
- Least favorite movie: *Spawn (1997)*  

I used the `calculateSimilarItems()` function from `recommendations.py`. This function works by first transforming the data from a user-based format to an item-based format, where each movie is associated with the users who rated it. It then compares pairs of movies by examining how similarly users rated both items. A similarity score is computed based on these shared ratings, allowing the system to identify which movies are most alike.

---

### Results

**Top 5 Movies Most Similar to Favorite Movie (*Pretty Woman (1990)*):**
- Wonderland (1997) — 1.0  
- Wings of Courage (1995) — 1.0  
- Three Lives and Only One Death (1996) — 1.0  
- That Old Feeling (1997) — 1.0  
- The Spanish Prisoner (1997) — 1.0  

**Bottom 5 Movies Least Similar to Favorite Movie:**
- Slingshot, The (1993) — 1.0  
- Sleepover (1995) — 1.0  
- Scream of Stone (1991) — 1.0  
- The Scarlet Letter (1926) — 1.0  
- Romper Stomper (1992) — 1.0  

---

**Top 5 Movies Most Similar to Least Favorite Movie (*Spawn (1997)*):**
- The War Room (1993) — 1.0  
- Total Eclipse (1995) — 1.0  
- That Darn Cat! (1965) — 1.0  
- The Tango Lesson (1997) — 1.0  
- Strawberry and Chocolate (1993) — 1.0  

**Bottom 5 Movies Least Similar to Least Favorite Movie:**
- Star Kid (1997) — 1.0  
- Sliding Doors (1998) — 1.0  
- Shooting Fish (1997) — 1.0  
- The Secret Agent (1996) — 1.0  
- Rough Magic (1995) — 1.0  

---

### Explanation of Function

- `calculateSimilarItems(prefs)`  
  This function converts the preference data from users to items and calculates similarity scores between movies. It uses a similarity metric (such as distance or correlation) to determine how closely related two movies are based on how users rated them.

---

### Observations

- The fact that many similarity scores are exactly 1.0 suggests that only a very small number of users rated both movies being compared. With limited overlapping ratings, similarity measures can become artificially high.
- The results do not always align intuitively with expected similarities, likely due to sparse data or limited shared ratings between users.
- Some recommended “similar” movies do not closely match the genre or style of the original movie.

---

### Do I Agree with the Results?

Not entirely. While some movies may share similarities based on user ratings, many of the results do not strongly align with my personal expectations. This suggests that the model captures rating patterns rather than true thematic or genre-based similarity.

---

### Conclusion

Item-based collaborative filtering provides a way to compare movies based on user behavior, but its effectiveness depends heavily on the quality and density of the data. In this case, the results highlight some limitations of the dataset, particularly in accurately reflecting real-world movie similarities.

## Q5. Filtering Movies with at Least 10 Ratings

### Process

To improve the quality of recommendations, I filtered the dataset to include only movies that have received at least 10 ratings. 

First, I counted how many times each movie was rated across all users. Then, I kept only the movies with 10 or more ratings and removed all others from the dataset. This resulted in a filtered version of the original preference data.

---

### Results

After filtering, the dataset contains:

- **1144 movies** with at least 10 ratings

---

### Observations

Filtering removes movies with very few ratings, which helps reduce noise in the data. Movies with only a small number of ratings can produce unreliable similarity and recommendation results.

---

### Did the Recommendations Improve?

After applying the filtering, I reran the recommendation and similarity computations using the filtered dataset. The results showed fewer extreme values and more consistent rankings, indicating improved reliability.

By removing low-rated (sparsely rated) movies:
- Similarity calculations become more reliable  
- Recommendations are based on stronger user consensus  
- The results are more meaningful and realistic  

---

### Conclusion

Filtering the dataset improves the quality of the recommendation system by ensuring that only well-rated and frequently reviewed movies are considered. This leads to more accurate and trustworthy recommendations.

## Q6. Ranking All Movies in the Dataset

### Process

To rank all movies in the MovieLens dataset, I computed the average rating for each movie along with the total number of users who rated it.

For each movie:
- I calculated the average rating
- Counted the number of ratings
- Sorted the movies in descending order by average rating
- Broke ties using the number of ratings (movies with more ratings ranked higher)

Additionally, I filtered the dataset to include only movies with at least 10 ratings to ensure more reliable rankings.

The full ranked list of all movies was saved in `movie_ranking.txt`.

---

### Results

**Top 10 Movies:**
1. Close Shave, A (1995) — 4.49 (112 ratings)  
2. Schindler's List (1993) — 4.47 (298 ratings)  
3. The Wrong Trousers (1993) — 4.47 (118 ratings)  
4. Casablanca (1942) — 4.46 (243 ratings)  
5. Wallace & Gromit: The Best of Aardman Animation (1996) — 4.45 (67 ratings)  
6. The Shawshank Redemption (1994) — 4.45 (283 ratings)  
7. Rear Window (1954) — 4.39 (209 ratings)  
8. The Usual Suspects (1995) — 4.39 (267 ratings)  
9. Star Wars (1977) — 4.36 (583 ratings)  
10. 12 Angry Men (1957) — 4.34 (125 ratings)  

---

**Bottom 10 Movies:**
1. Solo (1996) — 1.83 (12 ratings)  
2. Gone Fishin' (1997) — 1.82 (11 ratings)  
3. Kazaam (1996) — 1.80 (10 ratings)  
4. Free Willy 3: The Rescue (1997) — 1.74 (27 ratings)  
5. Robocop 3 (1993) — 1.73 (11 ratings)  
6. Lawnmower Man 2: Beyond Cyberspace (1996) — 1.71 (21 ratings)  
7. Bloodsport 2 (1995) — 1.70 (10 ratings)  
8. Amityville II: The Possession (1982) — 1.64 (14 ratings)  
9. Body Parts (1991) — 1.62 (13 ratings)  
10. Children of the Corn: The Gathering (1996) — 1.32 (19 ratings)  

---

### Observations

- The top-ranked movies are well-known and critically acclaimed films, suggesting strong agreement among users.
- These movies also have a high number of ratings, making their rankings more reliable.
- The bottom-ranked movies generally have low average ratings and fewer ratings, indicating weaker audience reception.

---

### Conclusion

By ranking movies based on average rating and number of ratings, the results reflect both popularity and quality. Filtering out movies with fewer ratings improves the reliability of the rankings and produces more meaningful results. 
