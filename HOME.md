#wallE

wallE는 우리 팀 이름입니다. 우리 팀은 [고려대학교](https://ko.wikipedia.org/wiki/%EA%B3%A0%EB%A0%A4%EB%8C%80%ED%95%99%EA%B5%90) 컴퓨터학과에 재학생들로 이루어져 있으며 이 프로젝트는 Data Science라는 과목에서 내준 과제를 위한 것입니다. 이 프로젝트는 [Neural Network](https://en.wikipedia.org/wiki/Artificial_neural_network)를 텍스트에 적용하는 것에 관한 것입니다. 어떤 글이 더 사람들의 감정을 자극할 수 있는 글인지를 판별해내는 것을 목표로 하고 있습니다. 그래서 궁극적으로는 여러 대학교의 [페이스북 대나무숲](https://www.facebook.com/koreabamboo)의 글들을 분류하여 책을 만들어 내는 것이 이 프로젝트의 최종목표입니다.

소스코드는 크게 4가지로 나눠집니다. 
- [[대나무숲에서 데이터를 가져오는 부분|Facebook]]
- [[학습에 필요한 데이터를 웹에서 가져오는 부분|Scraping]]
- [[데이터를 여러 알고리즘을 이용해 클러스터링 하는 부분|Clustering]]
- ㅎㅎ

우리는 주로 [파이썬](https://www.python.org/)으로 코드를 작성했고 [BeautifulSoup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)과 [scikit-learn](http://scikit-learn.org/stable)이라는 라이브러리와 [페이스북 Graph API](https://developers.facebook.com/docs/graph-api)를 활용했습니다.