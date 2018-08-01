Welcome to the berlin_hackathon wiki!

# Action List

* Description example of action

|Action ID| Type | Description | Remarks |
|:---|:---|:---|:---|
| 1 | Move | Move (target designation) |CameraFrontBustup, CameraFrontBody, CameraOut] possible by referring to the following specifications |
| 2 | LookAt | LookAt (target specification) | Target specification: [Camera, CameraInvert] (turning direction of 180 degree transfer not yet) |
| 8 | Emotional value change | EmotionChange ([id](#list-of-emotion), 30) |Increase or decrease specific emotional values. <br />Argument 1 [Emotion ID](#list-of-emotion)<br />Argument 2 Increase / decrease amount [-100 to 100]|
| 11 | Facial | Facial ([id](#list-of-facial-expressions), 90, 5000) | Argument 1 [facial expression ID](#list-of-facial-expressions)<br /> Argument 2 Blend amount is 0 to 100<br />Argument 3 duration (time in milliseconds) |
| 10 | Attention | Attention (target designation, moving area) | target specification: [Camera], moving area: [Body, Head, Eye] |
|16|Reset Attention|ResetAttention()| Stop attention |
|17|Wait|Wait(int)|Wait for the specified milliseconds. Actions executed before waiting are executed even while waiting.|
| 20 | Voice |Speech ([id](#audio-data-list) or string) | id: voice data and dialogue text of [specified ID](#audio-data-list), string: dialogue text |
| 21 | Play motion |Motion([id](#motion-list))|id: motion data of [specified ID](#motion-list)|
| 7 | Behavior cue clear | QueueClear () ||

# Motion List

|Motion ID|Name|Desc|
|:---|:---|:---|
| 1 | Run | Not a full-blown run, but a run gimmicky. Somewhat feminine way of running like arms enter inside |
| 2 | Walk | Face forward and walk normally |
| 3 | Hands up in front | Basic standing pose. Deliver a relaxed atmosphere. |
| 4 | Standing behind | Basic posture of posture posing |
| 6 | Point her finger | Points to a distance. It also serves as an angry pose |
| 7 | Turn around (left) | Look like turning back from being voiced from behind |
| 8 | Turn around (right) | Inverted version of ID 7 |
| 9 | Hit the waist | Somewhat intimidating posture posing (troubles, discontent) |
| 12 | Waving her hands | Waving her hands slightly with under the face |
| 13 | Attach hand to chin | Troubles placing hand on chin |
| 14 | Apply hands to the face | Apply her hands to both cheeks to being shy |
| 15 | Photo shooting (continuous pose) | Motion with multiple pauses |
| 16 | Photo shooting (Cheerful pose 1) | Pleasant pose |
| 17 | Photo shooting (heart) | Making heart gesture by hands |
| 18 | Surprised | Surprise by distracting her body |
| 19 | Tapping her hands | Showing that she made herself understood |

# Audio data list

`Voice_xxx.mp3`

|Audio data ID|Name|
|:---|:---|
| 2 | Nice to meet you |
| 11 | Please wait a moment |
| 20 | I want you to come closer to me |
| 21 | It's too far! |
| 23 | Look here! |
| 24 | Ah! |
| 25 | Look at that! |
| 26 | There is something over there |
| 27 | See it! |
| 29 | I can not see it well |
| 30 | There are various things! |
| 31 | I do want to ride it |
| 32 | There are plenty of living things |
| 33 | It's a fancy tableware I do want that too |
| 34 | It looks delicious! I feel hungry |
| 35 | I want to move my body when I see it |
| 36 | You will want it when you are seeing miscellaneous goods |
| 37 | It's a nice clothes! |
| 38 | It seems to be useful, I want them in my room too |
| 39 | I saw it for the first time - |
| 40 | Is not it rare that I do not see much? | 
| 41 | What are you doing? |
| 42 | It's an Umbrella! |
| 43 | It's a Bag! |
| 44 | It's a tie! |
| 45 | Is it a suitcase? |
| 46 | It's a bottle! |
| 47 | It's a chair |
| 48 | It's a table | 
| 49 | It's TV |
| 50 | It's a Mobile phone! |
| 51 | It's a book! |
| 52 | Please talk after me |
| 53 | Yes |
| 54 | It's Me! |
| 55 | I heard you perfectly |
| 56 | I can not catch it |
| 57 | I want you to say it again |
| 58 | I do not understand well... |
| 59 | I do not know | 
| 60 | Woohoo! |
| 61 | See you again |
| 62 | Good morning! |
| 63 | Hello! |
| 64 | Hey |
| 66 | You are |
| 67 | Yeah |
| 68 | I got it. |
| 69 | No, it's okay |
| 70 | I do not care | 
| 71 | Easy |
| 72 | I guess we have no choice |
| 73 | This time only |
| 74 | I see |
| 75 | What is it? |
| 76 | What? |
| 77 | Is that so? | 
| 78 | Well ... |
| 79 | See you next time |
| 80 | Well ...... |
| 81 | I will forgive you! |
| 82 | It can not be helped |
| 83 | I will not forgive you! |
| 84 | What should I do ... |
| 85 | It's cold. | 
| 86 | Woa!|
| 87 | Hehe |
| 88 | Ugh |
| 89 | gulp (squeeze your nose) |
| 90 | boohoo |
| 92 | cash |
| 93 | Kya |
| 94 | Mutsu |
| 98 | Woa |
| 101 | Wow! |
| 105 | No! |
| 106 | Nooooooooo! |
| 109 | Huh |
| 110 | Huh? |
| 111 | What? |
| 112 | Well... |
| 113 | Uhhhh... |
| 114 | Haha |
| 115 | Hahaha |
| 116 | Ah ... |
| 117 | Wow! |
| 118 | Oh ... |
| 139 | Ha ... | 
| 141 | What? |
| 142 | I'm happy |
| 143 | Yeah |
| 144 | It is sad |
| 145 | Scary! |
| 146 | I am angry |
| 147 | I am irritated |
| 148 | I am not good at it |
| 149 | I hate it ... |
| 150 | I was surprised! |
| 151 | It is interesting, is not it? | 
| 152 | It is cute |
| 153 | I love you |
| 154 | It was saved! | 
| 155 | Congratulations! |
| 156 | Great! |
| 157 | Awesome! |
| 158 | It's embarrassing! | 
| 159 | It's embarrassing |
| 161 | I expect it! |
| 162 | I'm looking forward to it |
| 163 | Please! |
| 164 | It is exciting! |
| 165 | I'm excited! |
| 166 | It was good! |
| 167 | It was fun! |
| 168 | Is not that stupid? |
| 169 | Is that so? |
| 170 | Hey ー |
| 173 | I am interested! |
| 174 | It will be fun! |
| 175 | Tell me ~! |
| 176 | You are right! |
| 177 | It's awesome! |
| 178 | I hope so! |
| 179 | I will do my best! |
| 180 | I believe it |
| 181 | I'm counting on you |
| 182 | Always thank you |
| 183 | I myself ... |
| 184 | Impossible ... |
| 185 | I can not do it anymore |
| 186 | It's embarrassing! | 
| 187 | Are you sad? | 
| 188 | Yes, yeah |
| 189 | That's right |
| 190 | I am anxious |
| 191 | Are you all right? |
| 192 | Are you OK? |
| 193 | It is frustrating |
| 194 | It is mortifying |
| 195 | Sloppy! |
| 196 | I feel lonely |
| 197 | I'm sorry |
| 198 | It's my fault |
| 199 | I'm disappointed... |
| 200 | no way ... |
| 201 | Why ... |
| 202 | It's painful |
| 203 | It hurts ... |
| 204 | It is dangerous |
| 205 | Please be careful! |
| 206 | I can not forgive ... |
| 207 | I got tired |
| 208 | Boring... |
| 209 | I can not accept it |
| 210 | Funny! |
| 211 | Really? |
| 212 | Is that so? |
| 213 | Waiting for you |
| 214 | But refuse! |
| 215 | Huhu |
| 216 | What? |
| 219 | It's embarrassing so next time |
| 220 | Do you say such a thing? |
| 223 | Huhu. Let's turn on the TV |
| 224 | ha ha |
| 225 | What? |
| 226 | What happened? |
| 227 | What is it? |
| 228 | and so on? |
| 229 | Ah! There is someone there |
| 230 | I also enjoyed it. See you again.
| 231 | Thank you. See you again. |
| 232 | Please take care of me today |
| 233 | Huhu |
| 234 | It's still night time |
| 235 | It's already nighttime |
| 236 | It's already noon |
| 237 | It's still noon |
| 238 | It's already morning |
| 239 | It's still morning |
| 240 | Well, what blood type do you think? |
| 242 | Do I look tidy? |
| 243 | What? Do I look I am selfish? |
| 244 | Do I look I am easy going? |
| 245 | What? Why? |
| 246 | What? Ok |
| 247 | I do not care | 
| 249 | Looks like this? |
| 250 | I guess it can not be helped |
| 251 | What is he doing? |
| 253 | It's the lowest |
| 254 | Stop it! |
| 255 | Good evening |
| 259 | It's a secret! |
| 260 | DOSUKOI! |
| 262 | Good |
| 263 | I can not do it |
| 264 | That's not true
| 265 | It's Monday |
| 266 | It's Tuesday |
| 267 | It's Wednesday |
| 268 | It's Thursday |
| 269 | It's Friday |
| 270 | It's Saturday,
| 271 | It's Sunday |
| 272 | You can drink a bottle of drinks | 

# List of emotion

|ID|Value|Desctiption|
|:---|:---|:---|
|1|Happiness|【Pleasure】 · happiness · happiness feeling|
|2|Sadness|【Sadness】 · sadness · unhappiness|
|3|Fear|【Fear】 · Fear |
|4|Anger|【Anger】 · irritation|
|5|Disgust|【Disgust】 · I am bad · I hate it|
|6|Surprise|【surprise】|
|7|Pleasure|【Fun】 · Fun |
|8|Love|【[Affection】 · compassion · love feeling|
|9|Gratitude|【Gratitude】 · Feelings of gratitude · Remembrance|
|10|Congratulation|【Congratulation】 · Feeling of blessing (empathy)|
|11|Shyness|【Included Mind】 · Empathy|
|12|Expectation|【Expectation】 · hope · desire · desire|
|13|Euphoria|【Exaltation】 · Feeling of euphoria|
|14|Relief|【Reliability】 · Relieving feeling|
|15|Motivation|【Motivation】 · motivation · crazy · enthusiasm · enthusiasm|
|16|Assuredness|【Confidence】 · belief · indomitable spirit|
|17|Pride|【Self-esteem】 · Proud · Superiority|
|18|Contempt|【Disdain】 · disdain · feelings of making a small fool|
|19|Schadenfreude|【Good taste】 · Karuai · Meshiba|
|20|Interest|【Interest】 · interest · curiosity|
|21|Adoration|【Adore】 · Envy · Reverence|
|22|Contentment|【Satisfaction】 · Satisfaction|
|23|Confidence|【Trust feeling】 · Feelings to trust|
|24|Inferiority|【Inferior Sense】 ・Powerlessness ・Stopping|
|25|Shame|【Shame】 · Embarrassment|
|26|Pity|【Compassion】 · Compassion (empathy)|
|27|Melancholy|【Melancholy】 · sadness · sadness|
|28|Anxiety|【Anxiety】 · Anxiety · Concern|
|29|Regret|【Regret】 · regret · regret · mind|
|30|Boredom|【Fatigue】 · Bored feelings|
|31|Envy|【Jealousy】 · feelings of jealousy|
|32|Desolation|【Loneliness】 · Emptiness · Loneliness|
|33|Suffering|【Suffering】 · Pain|
|34|Guilt|【Guilt feelings】 · Mercilessness · Self-responsibility|
|35|Panic|【Embarrassment】 · Feeling confused|
|36|Vigilance|【Warning Heart】 · Feeling to be careful|
|37|Distrust|【Distrust of Feeling】 · Doubtful feelings|
|38|Shock|【Death】 · Shock|
|39|Awe|【Awe】 · Feeling respect for fear|
|40|Hostility|【Hostilities】・The enemy’s heart and rebellion|
|41|Disrespect|【Exaltation】 · Feeling contempt|
|42|Discontent|【Feeling of dissatisfaction】 · Displeased feelings|
|43|Hatred|【Hatred】 · Hatred|
|44|Indignation|【Righteousness】 · indignation · justice sense|
|45|Disappointment|【Disappointment】 · Disappointment · Despair · Disappointment · Disappointment|

# List of facial expressions

|ID|Description|
|:---|:---|
|0|Expressionless|
|1|Pleasure line|
|2|Sorrow system|
|3|Fear system|
|4|Angry system|
|5|Aversion|
|6|Surprising system|
|7|Joy + sorrow system|
|8|Pleasure + fear system|
|9|Joy + anger|
|10|Joy + disgust|
|11|Joy + surprise|
|12|Sorrow + fear system|
|13|Sadness + angry system|
|14|Sadness + disgust|
|15|Sorrow + surprise system|
|16|Fear + angry system|
|17|Fear + disgust|
|18|Fear + surprise system|
|19|Anger + aversion|
|20|Anger + surprise system|
|21|Aversion + surprise system|

# Object recognition list

|ID|Object Label|
|:---|:---|
|1|person|
|2|bicycle|
|3|car|
|4|motorcycle|
|5|airplane|
|6|bus|
|7|train|
|8|truck|
|9|boat|
|10|traffic light|
|11|fire hydrant|
|13|stop sign|
|14|parking meter|
|15|bench|
|16|bird|
|17|cat|
|18|dog|
|19|horse|
|20|sheep|
|21|cow|
|22|elephant|
|23|bear|
|24|zebra|
|25|giraffe|
|27|backpack|
|28|umbrella|
|31|handbag|
|32|tie|
|33|suitcase|
|34|frisbee|
|35|skis|
|36|snowboard|
|37|sports ball|
|38|kite|
|39|baseball bat|
|40|baseball glove|
|41|skateboard|
|42|surfboard|
|43|tennis racket|
|44|bottle|
|46|wine glass|
|47|cup|
|48|fork|
|49|knife|
|50|spoon|
|51|bowl|
|52|banana|
|53|apple|
|54|sandwich|
|55|orange|
|56|broccoli|
|57|carrot|
|58|hot dog|
|59|pizza|
|60|donut|
|61|cake|
|62|chair|
|63|couch|
|64|potted plant|
|65|bed|
|67|dining table|
|70|toilet|
|72|tv|
|73|laptop|
|74|mouse|
|75|remote|
|76|keyboard|
|77|cell phone|
|78|microwave|
|79|oven|
|80|toaster|
|81|sink|
|82|refrigerator|
|84|book|
|85|clock|
|86|vase|
|87|scissors|
|88|teddy bear|
|89|hair drier|
|90|toothbrush|
|91|naganegi|

# Audio Recognition List

|type|sense|detail|
|:---|:---|:---|
|Audio|rachel|名前呼び系|
|Audio|hey|呼びかけ系|
|Audio|goodmorning|おはよう系|
|Audio|hello|こんにちは系|
|Audio|goodevening|こんばんは系|
|Audio|i'mhome|ただいま系|
|Audio|welcomehome|おかえり系|
|Audio|whatyear|年を聞く系|
|Audio|whatmonth|月を聞く系|
|Audio|whatday|日を聞く系|
|Audio|whatdayoftheweek|曜日を聞く系|
|Audio|whattime|時間を聞く系|
|Audio|howareyou|調子を聞く系|
|Audio|angry|怒ってるか聞く系|
|Audio|hot|暑い系|
|Audio|warm|暑い系|
|Audio|cold|寒い系|
|Audio|tired|疲れ系|
|Audio|bothersome|疲れ系|
|Audio|queasy|怒り系|
|Audio|frustrating|怒り系|
|Audio|getangry|怒り系|
|Audio|terrible|恐れ系|
|Audio|cute|ほめる系|
|Audio|beautiful|ほめる系|
|Audio|beauty|ほめる系|
|Audio|amazing|おだてる系|
|Audio|grate|おだてる系|
|Audio|marvelous|おだてる系|
|Audio|excellent|おだてる系|
|Audio|wonderful|おだてる系|
|Audio|genius|おだてる系|
|Audio|notgood|いまいち系|
|Audio|like|告白系|
|Audio|love|告白系|
|Audio|marryme|プロポーズ系|
|Audio|serious|本気系|
|Audio|welldone|達成系|
|Audio|yay|達成系|
|Audio|i'msorry|謝罪系|
|Audio|forgiveme|謝罪系|
|Audio|donotignore|無視系|
|Audio|stop|待って系|
|Audio|comeoverhere|こっちきて系|
|Audio|followme|ついてきて系|
|Audio|well|汎用共感系|
|Audio|alot|汎用多さ共感系|
|Audio|good|汎用良さ共感系|
|Audio|tasty|汎用食欲共感系|
|Audio|want|汎用物欲共感系|
|Audio|ride|乗り物共感系|
|Audio|playsports|スポーツ用品共感系|
|Audio|yes|Yes系|
|Audio|no|No系|