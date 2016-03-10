[BeautifulSoup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)은 웹 스크랩을 하기 위한 파이썬 라이브러리입니다.

다음은 기본적은 예제입니다.

```{.python}
from bs4 import BeautifulSoup
import urllib

r = urllib.urlopen('http url').read()
b = BeautifulSoup(r)
tds = b.find_all(태그 이름,클래스 이름)
for td in tds:
    a = td.find('a')#td안에 있는 a태그에 접근
    a['href'] #a태그의 href 어트리뷰트에 접근
    td.text #td 태그 안에 있는 텍스트
```
BeautifulSoup는 태그를 아이디,클래스,어트리뷰트 값 기준으로 찾을 수 있게 도와줍니다. 태그의 부모,자식간의 관계도 파악하고 있기 때문에 자유롭게 이동 가능합니다.

이 라이브러리를 이용하여
http://djhpoem.co.kr

http://essay.or.kr

http://www.essayistclub.or.kr

http://www.qtessay.or.kr

http://www.supil.or.kr

의 사이트에서 데이터를 모았습니다.