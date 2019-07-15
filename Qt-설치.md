Qt install

참고 : 
- https://wiki.qt.io/install_Qt_5_on_Ubuntu
- https://promobile.tistory.com
- https://webnautes.tistory.com

0. 기존에 설치된 Qt4 버전이 있다면 제거
apt-get purge --auto-remove libqt4-dev

1. Qt 설치에 필요한 환경 설정
sudo apt-get install build-essential
sudo apt-get install libfontconfing1
sudo apt-get install mesa-common-dev
sudo apt-get install libglu1-mesa-dev -y

3. 퍼미션 변경
chmod -x qt-opensource-linux-x64-5.x.x.run
./qt-opensource-linux-x64-5.x.x.run

3-1. 경로
경로는 User폴더 밑에 설치하는게 컴파일하는데에 편하다고 한다.
/home/user/Qt5

4. Account
Account 안하면 안된다고 한다. 다른 분은 Skip해도 된다고 했지만 sing-up 선택.

5. 환경추가
설치완료후 1) .bashrc 파일 수정 (/home 디레토리) 2) 마지막 줄에 아래뇽을 추가한다. 3) 패스 환경 추가 4) qt 버전 확인, 버전이 다르다면 apt-get remove 명령으로 qt 제거

(1) gedit ~/.bashrc

(2) export PATH=/home/yeol/Qt5/5.13.0/gcc_64/bin/:/home/webnatues/Qt5/Tools/QtCreator/bin/:$PATH

(3) source ~/.bashrc

(4) qmake -version
