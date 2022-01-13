# 확장 프로그램 설치
현재 해당 프로젝트는 크롬 웹 스토어에는 올라와 있지 않으므로, 개발자 모드를 활성화 하여 설치하여야 합니다.
## 다운로드 
해당 github의 release 탭 혹은 [링크](https://github.com/mbin96/youtube_ass_subtitle/archive/refs/tags/latest.zip) 에서 가장 최신 릴리즈를 다운로드 받습니다. 이후 적절한 경로에 압축 해제합니다.
## 설치 
![extensions 페이지로 이동](image/install/jump_chrome_extention.png)  
크롬을 실행하고, 주소 창에 `chrome://extensions/` 을 입력하여 확장 프로그램 탭으로 이동합니다.  
![개발자 모드 활성화](image/install/enable_dev_mode.png)  
페이지 첫번째 열 우측에 있는 `개발자 모드` 토글 버튼을 클릭하여 개발자모드를 활성화 합니다.  
![압축해제된 확장 프로그램을 로드합니다](image/install/extention_load.png)  
페이지 두번째 열 좌측에 있는 `압축해제된 확장 프로그램을 로드합니다.` 버튼을 클릭합니다. 폴더를 지정하기위한 창이 팝업 됩니다.  
![압축해제된 경로 지정](image/install/find_folder.png)  
앞서 다운로드한 압축 파일의 해제 경로로 이동하고 하단 폴더 선택 버튼을 클릭합니다.  
![확장프로그램 설치 확인](image/install/success.png)  
youtube ass subtitle 확장 프로그램이 잘 설치 되었는지 확인합니다.  

# 확장 프로그램 적용
![youtube 페이지로 이동](image/usage/play_youtube.png)   
자막을 적용하기 원하는 youtube 영상으로 이동합니다. 이후 주소창 옆의 퍼즐모양의 확장 프로그램 버튼을 클릭 합니다.  
![youtube ass subtitle 확장프로그램 클릭](image/usage/extention_tab.png)  
설치된 확장 프로그램중 youtube ass subtitle 을 클릭합니다.  
![자막 파일 로드](image/usage/ass_subtitle_wo_file.png)  
subtitle file 아래 `파일 선택` 버튼을 클릭합니다. 이후 운영체제의 파일선택 창에서 자막 파일을 선택합니다.  
자막에 폰트를 적용하고 싶으신경우 font file 아래 `파일 선택` 버튼을 클릭하고 폰트 파일을 선택합니다. 여러개의 파일을 지정할 수 있습니다.    
![자막 파일 로드 완료](image/usage/ass_subtitle_w_file.png)  
파일 선택이 완료되면 `load subtitle` 버튼이 활성화 됩니다. `load subtitle` 버튼을 클릭하면 자막 파일이 영상에 적용됩니다.  
![자막 적용된 영상](image/usage/apply_sub.png)  
자막이 성공적으로 적용되었습니다.  
본 스크린샷에는 [카이란](https://blog.naver.com/qtr01122) 님이 만드신 자막을 이용 하였습니다.

# troubleshooting
## 자막이 적용되지 않아요.
- 구글 크롬이 **최신버전**인지 확인해 주세요. 해당 확장 프로그램은 크롬 96, 97 버전에서 동작을 확인하였습니다.
- 확장 프로그램 설치전 유튜브 웹페이지가 열려 있었다면 설치 이후 **새로고침** 해주셔야 합니다. 
   
위와 같은 사항을 확인하였음에도 동작하지 않는다면 트위터 @xecachan로 연락 주시거나 github 이슈로 등록해주세요! 
