## 1. Overview
URF Omikuji is sacred lots. A kind of fortune-telling. The result luck rank depends on a match duration time of a URF match selected randomly.

## 2. Demo

(1)Access here.
  http://ulgapp.appspot.com/urf/urfquiz.html

(2)Click the "Draw" button.

(3)Your luck rank will be displayed.

(4)You can see the match detail on the LoL official page from the link "Match History" below.

![URF Omikuji Demo](http://2.bp.blogspot.com/-zKldC4UVL_A/VTF_yB8gDtI/AAAAAAAADWM/PceXhR96rVE/s1600/20150418_URF_Omikuji_demo.png)

## 3. Program
### 3-1. Environment
Server : Google App Engine

Language : Java, JavaScript, ajax, HTML

Browser: Chrome

IDE : Eclipse

### 3-2. Flow
(1)Server

(1-1)Pick time randomly with 5 minute offset

(1-2)Call API(api-challenge-v4.1) and get an URF match id list.

(1-3)Pick an URF match id from the list randomly.

(1-4)Call API(match-v2.2 and lol-static-data-v1.2), then get a match detail and champions details.

(1-5)Put the data into JSON and return to the client.


(2)Client

(2-1)Parse JSON and put them on HTML by using JavaScript and ajax.


![URF Omikuji Program Flow](http://2.bp.blogspot.com/-q5-foKHOid4/VTGNyYBVv8I/AAAAAAAADWk/zW8MvhzjRoU/s1600/20150418_URF_Omikuji_system.png)