# CS409 산학협력 프로젝트
## 광고 및 스팸 댓글 데이터 분석

### 참여인원
* 멘토: 김성민
* 팀원1: 08 이한길
* 팀원2: 10 이재서
* 팀원3: 14 이승우

'''
♨100%합법※웹사이트★국내순위★※16위※§§문서2071361개◐무료◑가입§§☞부담감NO☜※누구나※§참여§가능§㈜나무위키▷▷전통☞암묵의 룰→따라♣♣♬예시역할♬☆☆♠♠광고체♥♥☆☆작성＊＊☎https://namu.wiki/w/%EA%B4%91%EA%B3%A0%EC%B2%B4
'''

### Project Objective
#### 멘토의 요청
> **데이터 분석**을 통해 댓글 사용자에게 불편을 끼 칠 수 있는 **유해 댓글**에 대한 효과적인 대응 방안 또는 **모델의 제시**

> **스팸 대응**에 관한 **비용 소모**를 줄이고 대응 프로세스가 보다 정확하고 신속해지도록 도움을 주는 결과물이 되어야 함

### Problem/Requirement

#### Problems

#### Issues in Society

1. [[사설]인터넷 욕설 유형 11만개가 넘는다니](http://www.etnews.com/20180905000312)
2. [[노트북을 열며] 네이버가 댓글 없애야 하는 4가지 이유](https://news.joins.com/article/22569708)
3. [[취재파일] 어느 중소업체 사장의 충격…댓글 문화의 일그러진 자화상](https://news.sbs.co.kr/news/endPage.do?news_id=N1004669174)

#### Issues in Naver

1. Lack of Resources to control users' comments from CS Departments.
2. Legal Risk occurred

#### Requirements
1. Analyze users' comment with Ads or toxic character. 
2. Categorize comments more deeply by its emotional character.
3. Observing system for comment operator in CS Department.

### Related work
1. [Toxic Comment Classification Challenge](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge)
2. [Toxic Comment Detection, Competition-2, 2018](https://www.kaggle.com/c/competition-2-lingvo-hse-2018-toxic-comment)
3. [ITESM Toxic Comment Classification](https://www.kaggle.com/c/itesm-toxic-comment-classification)
4. [Detecting Insults in Social Commentary](https://www.kaggle.com/c/detecting-insults-in-social-commentary)
5. [(Dataset) May 2015 Reddit Comments](https://www.kaggle.com/c/itesm-toxic-comment-classification)
6. [(Dataset) toxic-comment](https://www.kaggle.com/miemiekurisu/toxiccomment)
7. [(Dataset) New York Times Comments](https://www.kaggle.com/aashita/nyt-comments)

### Solution/Approaches

* Refer to the latest state-of-the-art techniques used for classifying english comments.
* Build a deep learning model that can classify toxic comments.
* Improve and tune the model to suit better in the context of the Korean language.

#### Function

To be implemented incrementally in the following order:

1. Determine if a comment contains advertisement (binary classification)
2. Categorize the comments into different themes of toxicity (insult, hatred, etc...)
3. Measure the toxicity of a comment based on a metric developed by our team

Backlog:

1. Emotional detection and recognition of comments

#### Technical challenges

1. NLP with Korean has fewer resources than with English.
2. Existing techniques that work for English may not be suited for Korean.

### Schedule (tentative)

#### Sprint1 (Sep 17 ~ Sep 28)
* Research of related work
* Analyze / familiarize with domain (+ data)
#### Sprint2 (Oct 1 ~ Oct 12)
* Implementation of simple binary classification model
#### Sprint3 (Oct 15 ~ Oct 26)
* **Midterm Week**
* Midterm presentation
* Project Documentation (1st. Doc.) Due
#### Sprint4 (Oct 29 ~ Nov 9)
* Implementation of themed classification model
#### Sprint5 (Nov 12 ~ Nov 23)
* Implementation of toxicity scale scoring model
#### Sprint6 (Nov 26 ~ Dec 7)
* Implementation of emotion detection and analysis model
#### Sprint7 (Dec 10 ~ Dec 21)
* **Final Week**
* Final presentation
* Project Documentation (Revised. Doc.) Due

### R&R (Role & Responsibility)

#### 김성민
* Mentor
* Product Owner

#### 이한길
* Dev Obs
* Project Manager (Scrum Master)
* Sponsor(Coffee & Meal)

#### 이재서
* Model Developer
* Software Designer

#### 이승우
* Model Developer
* Software Designer

### Constraints

#### Risk
* 휴학
* 드랍
* 출산

#### Resources
* Server / Testing Device

#### Quality
* Execution time
* Analytics accuracy

#### Scope
* Did we solve the first problem?
* Can we expand our scope to other categories?

#### Time
* Did we finish until sprint duration? 

#### Cost
* Can 한길 pay all the coffee and meals during the projects?
