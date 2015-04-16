#Feature Breakdown
The majority of the features in the *Random Acts of Pizza* dataset are a mix between continuous and textual data.  In addition, the test and train sets have different feature availability; the test set reflects what information is only available at post time.  

- **giver_username_if_known**: _Reddit username of giver if known, i.e. the person satisfying the request ("N/A" otherwise)._
    - Type: Nominal, Textual
    - Available at posting time: Yes
    - Data: Textual names, or "N/A" if not provided
    - Transform: NLP into categories, or Discretization 
    - Notes: 

- **number_of_downvotes_of_request_at_retrieval**: _Number of downvotes at the time the request was collected._
    - Type: Continuous
    - Available at posting time: No
    - Data: Numerical Integers
    - Transform: Log or scale
    - Notes: Data looks normal once shifted/transformed

- **number_of_upvotes_of_request_at_retrieval**:_ Number of upvotes at the time the request was collected._
    - Type: Continuous
    - Available at posting time: No
    - Data: Numerical Integers
    - Transform: Log or scale
    - Notes:

- **post_was_edited**: _Boolean indicating whether this post was edited (from Reddit)._
    - Type: Boolean, Nominal combo
    - Available at posting time: No
    - Data: 0 or unix time stamp "1344732948"
    - Transform: Binary transformation recommended
    - Notes: Extremely sparse true values

- **request_id**: _Identifier of the post on Reddit, e.g. "t3_w5491"._
    - Type: Nominal, Textual
    - Available at posting time: Yes
    - Data: Textual usernames
    - Transform: NLP or Regex to discrete categories
    - Notes: 

- **request_number_of_comments_at_retrieval**: _Number of comments for the request at time of retrieval._
    - Type: Continuous
    - Available at posting time: No
    - Data: Numerical Integers
    - Transform: Log or scale
    - Notes: Decay-looking graph

- **request_text**: _Full text of the request._
    - Type: Nominal, Textual
    - Available at posting time: No
    - Data: Textual requests in sentences or paragraphs
    - Transform: NLP or Regex to discrete categories
    - Notes: 

- **request_text_edit_aware**: _Edit aware version of "request_text". We use a set of rules to strip edited comments indicating the success of the request such as "EDIT: Thanks /u/foo, the pizza was delicous"._
    - Type: Nominal, Textual
    - Available at posting time: Yes
    - Data: Textual requests in sentences or paragraphs
    - Transform: NLP or Regex to discrete categories
    - Notes: 

- **request_title**: _Title of the request._
    - Type: Nominal, Textual
    - Available at posting time: Yes
    - Data: Textual title
    - Transform: NLP or Regex to discrete categories
    - Notes: 

- **requester_account_age_in_days_at_request**:_ Account age of requester in days at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Float numerical
    - Transform: Scale, Log transforms
    - Notes: Negative exp. decay shape

- **requester_days_since_first_post_on_raop_at_request**: _Number of days between requesters first post on RAOP and this request (zero if requester has never posted before on RAOP)._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Float numerical
    - Transform: Categorical discretization or binary transform
    - Notes: 

- **requester_days_since_first_post_on_raop_at_retrieval**: _Number of days between requesters first post on RAOP and - time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Float numerical
    - Transform: Categorical discretization or binary transform
    - Notes: Data looks evenly distributed (nearly flat)

- **requester_number_of_comments_at_request**: _Total number of comments on Reddit by requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Categorical discretization, log or scale
    - Notes: Roughly normal distribution once transformed

- **requester_number_of_comments_at_retrieval**: _Total number of comments on Reddit by requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Categorical discretization, log or scale
    - Notes: semi-normal distribution once transformed

- **requester_number_of_comments_in_raop_at_request**: _Total number of comments in RAOP by requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary transform
    - Notes: Very skewed data

- **requester_number_of_comments_in_raop_at_retrieval**: _Total number of comments in RAOP by requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Categorical discretization, log or scale
    - Notes: semi-normal distribution once transformed

- **requester_number_of_posts_at_request**: _Total number of posts on Reddit by requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary transform
    - Notes: Very skewed data

- **requester_number_of_posts_at_retrieval**: _Total number of posts on Reddit by requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Binary transform
    - Notes: Very skewed data

- **requester_number_of_posts_on_raop_at_request**: _Total number of posts in RAOP by requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_number_of_posts_on_raop_at_retrieval**: _Total number of posts in RAOP by requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_number_of_subreddits_at_request**: _The number of subreddits in which the author had already posted in at the time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary, discrete categorical, MLE
    - Notes: Exponential decay

- **requester_received_pizza**:_ Boolean indicating the success of the request, i.e., whether the requester received pizza._
    - Type: Boolean, Discrete
    - Available at posting time: No
    - Data: Boolean
    - Transform: N/A
    - Notes: TARGET data

- **requester_subreddits_at_request**: _The list of subreddits in which the author had already posted in at the time of request._
    - Type: List
    - Available at posting time: Yes
    - Data: List of Text (Nominal data)
    - Transform: Binarization, discretization of values
    - Notes: List of other reddits posted in.  May need additional search capabilities to generate rule set.

- **requester_upvotes_minus_downvotes_at_request**: _Difference of total upvotes and total downvotes of requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_upvotes_minus_downvotes_at_retrieval**: _Difference of total upvotes and total downvotes of requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_upvotes_plus_downvotes_at_request**: _Sum of total upvotes and total downvotes of requester at time of request._
    - Type: Continuous, Ratio
    - Available at posting time: Yes
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_upvotes_plus_downvotes_at_retrieval**: _Sum of total upvotes and total downvotes of requester at time of retrieval._
    - Type: Continuous, Ratio
    - Available at posting time: No
    - Data: Integer numerical
    - Transform: Binary, discrete categorical
    - Notes: Very skewed data

- **requester_user_flair**: _Users on RAOP receive badges (Reddit calls them flairs) which is a small picture next to their username. In our data set the user flair is either None (neither given nor received pizza, N=4282), "shroom" (received pizza, but not given, N=1306), or "PIF" (pizza given after having received, N=83)._
    - Type: Nominal, Textual
    - Available at posting time: No
    - Data: Discrete Nominal
    - Transform: Binary, discrete categorical
    - Notes:

- **requester_username**: _Reddit username of requester._
    - Type: Nominal, Textual
    - Available at posting time: Yes
    - Data: Textual (Nominal)
    - Transform: NLP
    - Notes: Extract numbers, valid years, or keywords such as "student"

- **unix_timestamp_of_request**: _Unix timestamp of request (supposedly in timezone of user, but in most cases it is equal to the UTC timestamp -- which is incorrect since most RAOP users are from the USA)._
    - Type: Continuous, Interval
    - Available at posting time: Yes
    - Data: Values such as "1308959819" that need additional processing to be converted into meaningful data
    - Transform: Discretization into night/day, evening/late evening recommended.
    - Notes: Collinear with unix_timestamp_of_request_utc once transformed

- **unix_timestamp_of_request_utc**: _Unit timestamp of request in UTC._
    - Type: Continuous, Interval
    - Available at posting time: Yes
    - Data: Values such as "1308959819" that need additional processing to be converted into meaningful data
    - Transform: Discretization into night/day, evening/late evening recommended.
    - Notes: Collinear with unix_timestamp_of_request once transformed

#NLP Feature Extraction with Java (Stanford NLP package)

- **sentiment score**: sentiment score on request
    - Type: Interval
- **isPizzaMentioned**: Whether the user mentioned Pizza in his request or not
    - Type: Boolean
- **Length**: Length of user request
    - Type: Interval

