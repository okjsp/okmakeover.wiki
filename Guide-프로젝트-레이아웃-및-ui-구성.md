## 디렉토리 레이아웃 ##
* 기능별 모듈화에 중점
* [Directory Layout that Scales with the Project](http://blog.artlogic.com/2013/05/02/ive-been-doing-it-wrong-part-1-of-3/) 참고
<ul>
 <li>src/</li>
   <ul>
       <li>app/</li>
          <ul>
            <li>jobs/</li>
                 <ul>
                     <li>controllers/</li>
                          <ul>
                             <li>MatchingController.js</li>
                          </ul>
                     <li>directives/</li>
                     <li>filters/</li>
                     <li>services/</li>
                    <li>jobs.js</li>
                    <li>jobs.tpl.html(템플릿)</li>
                    <li>jobs.m.tpl.html(모바일 템플릿)</li>
                 </ul>



          </ul>
         <ul>
            <li>tech_qna/</li>
                   <ul>
                     <li>controllers.js</li>
                     <li>directives.js</li>
                     <li>filters.js</li>
                     <li>services/</li>
                           <ul>
                             <li>QnAService.js</li>
                          </ul>
                    <li>tech_qna.js</li>
                    <li>tech_qna.tpl.html(템플릿)</li>
                    <li>tech_qna.m.tpl.html(모바일 템플릿)</li>
                 </ul>
          </ul>
       <li>assets/</li>
                         <ul>
                             <li>css/</li>
                             <li>images/</li>
                          </ul>
       <li>components/</li>
                         <ul>
                             <li>require.js</li>
                             <li>jquery.js</li>
                             <li>angular.js</li>
                          </ul>
       <li>index.html</li>
    </ul>
</ul>

## PC UI ##
* [Twitter Bootstrap](http://getbootstrap.com/)
* [AngularUI](http://angular-ui.github.io/)
* [AngularJS Placeholders](http://joshdmiller.github.io/angular-placeholders)

## 모바일 UI##
* [angular-mobile](https://github.com/angular/angular.js/tree/master/src/ngMobile)
* [Topcoat UI Toolkit](http://topcoat.io/)
* [Angular 샘플 모바일 사이트](http://ajoslin.github.io/angular-mobile-nav/)