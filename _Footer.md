모든 HTML 문서는 <! DOCTYPE html>과 같은 문서 유형 선언으로 시작해야합니다.

HTML 문서 자체는 <html>로 시작하고 </ html>로 끝납니다.

HTML 문서의 보이는 부분은 <body>와 </ body> 사이에 있습니다.

HTML Heading 은 <h1> ~ <h6> 태그로 정의됩니다.
	검색 엔진은 Heading 을 사용하여 웹 페이지의 구조와 내용을 색인화합니다.
	사용자는 종종 해당 제목으로 페이지를 훑어 봅니다. 문서 구조를 표시하려면 Heading를 사용하는 것이 중요합니다.
	<h1> 표제는 주 표제 다음에 <h2> 표제 다음 덜 중요한 <h3> 등으로 사용되어야합니다.
	각 HTML 표제에는 기본 크기가 있습니다.  그러나 CSS font-size 속성을 사용하여 style 속성을 사용하여 모든 제목의 크기를 지정할 수 있습니다.

HTML 단락은 <p> 태그로 정의됩니다.

HTML 링크는 <a> 태그로 정의됩니다.
	링크 대상은 href 속성에 지정됩니다.

HTML 이미지는 <img> 태그로 정의됩니다.
	소스 파일 (src), 대체 텍스트 (alt), 너비(width) 및 높이(height)가 속성으로 제공됩니다.
	
HTML 버튼은 <button> 태그로 정의됩니다.	

HTML 목록은 
	<ul> (정렬되지 않은 / 글 머리 목록) 또는 
	<ol> (정렬 / 번호 매기기 목록) 태그, 
	에 따라오는 <li> 태그 (목록 항목) 에 정의됩니다.
	
	<ul><li>목록항목</li><li>목록항목</li>...</ul>
	<ol><li>목록항목</li><li>목록항목</li>...</ol>
	
HTML Horizontal Rules
	<hr> 태그는 HTML 페이지에서 주제별 나누기를 정의하며 가장 자주 가로 규칙으로 표시됩니다.
	<hr> 요소는 HTML 페이지에서 내용을 분리하거나 변경을 정의하는 데 사용됩니다.
	
HTML Line Breaks
	<br> 줄바꿈
	
HTML <pre> 는 서식이 미리 지정된 텍스트를 정의합니다.
	<pre> ~ </pre>안의 텍스트는 고정 너비 글꼴 (일반적으로 Courier)로 표시되며 공백과 줄 바꿈을 모두 유지합니다.	
	
HTML <q> 는 Short Quotations
	<q> ~ </q> : "~"
	
HTML <blockquote> 은 다른 소스에서 인용된 섹션을 정의합니다.
	브라우저는 일반적으로 <blockquote> 요소를 들여 쓰기합니다.	
	<blockquote cite="http://www.worldwildlife.org/who/index.html">
	 ...
	</blockquote>	
	
HTML <abbr> 은 약어 또는 머리 글자를 정의합니다.
	<p>The <abbr title="World Health Organization">WHO</abbr> was founded in 1948.</p>
	
HTML <address> 은 문서 또는 기사의 연락처 정보 (작성자 / 소유자)를 정의합니다.
	<address> 요소는 일반적으로 기울임 꼴로 표시됩니다. 대부분의 브라우저는 요소 앞뒤에 줄 바꿈을 추가합니다.
	
HTML <cite> 는 저작의 제목을 정의합니다.
	브라우저는 대개 기울임 꼴로 <cite> 요소를 표시합니다.	
	
HTML <bdo> 는 현재 텍스트의 방향을 재정의한다.
	<bdo dir="ltr">~</bdo>
	ltr	: Left-to-right text direction
	rtl	: Right-to-left text direction



	

속성	
	모든 HTML 요소는 속성을 가질 수 있습니다.
	속성은 요소에 대한 추가 정보를 제공합니다.
	속성은 항상 시작 태그에 지정됩니다.
	속성은 일반적으로 다음과 같이 이름 = "값" 쌍으로옵니다. name = "value"
	
href 속성
	HTML 링크는 <a> 태그로 정의됩니다. 링크 주소는 href 속성에 지정됩니다.	
	
src 속성
	HTML 이미지는 <img> 태그로 정의됩니다.
	이미지 소스의 파일 이름은 src 속성에 지정됩니다.	
	
width와 height 속성 : 너비와 높이를 지정합니다.
	너비와 높이는 기본적으로 픽셀 단위로 지정됩니다. 그래서 width = "500"은 500 픽셀 너비를 의미합니다.
	
alt 속성
	alt 속성은 이미지를 표시 할 수없는 경우 사용할 대체 텍스트를 지정합니다.	
	
style 속성
	style 속성은 색상, 글꼴, 크기 등과 같은 요소의 스타일을 지정하는 데 사용됩니다.	
	
lang 속성
	문서의 언어는 <html> 태그에서 선언 할 수 있습니다. 언어는 lang 속성으로 선언됩니다.
	<html lang="en-US">
	
title 속성
	title 속성은 <p> 요소에 추가됩니다. 단락 위로 마우스를 가져 가면 title 속성의 값이 툴팁으로 표시됩니다.	
	
제안
	속성은 소문자로 써라. (HTML5는 제한이 없지만 W3C에선 소문자를 요구한다)
	속성은 인용부호("속성")로 안에 써라. (HTML5는 제한이 없지만 W3C에선 인용부호 사용을 요구한다)
	그리고, 속성값에 스페이스가 있다면 속성이 잘 못 표시될 수 있다.
	속성값을 둘러 싼 인용부호는 큰따옴표를 주로 사용하지만, 경우에 따라 작은따옴표를 사용하기도 한다.
	
	
HTML style 속성
	문법: <tagname style="property:value;">
	property : CSS property. value : CSS value.
	
	style="background-color:powderblue;" 
	style="color:red;" 
	style="font-family:verdana;" 
	style="font-size:300%;" 
	style="text-align:center;"
	
	
HTML Formatting Elements	
	<b> - Bold text
	<strong> - Important text
	<i> - Italic text
	<em> - Emphasized(강조된) text, 기울어진 텍스트로 나옴.
	<mark> - Marked text. (노랑 배경색)
	<small> - Small text
	<del> - Deleted text. (글자에 -로 삭제표시) 
	<ins> - Inserted text. (글자밑에 _로 표시)
	<sub> - Subscript text. (위 첨자)
	<sup> - Superscript text. (아래 첨자)