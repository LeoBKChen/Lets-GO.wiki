## 會員
 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
註冊|120.114.134.100/register|GET|nkname,realname,account<br />,password,email<br />phone,birthday|true(註冊成功)<br />false(已被使用)
登入|120.114.134.100/loginmember|GET|account,password|success:true(登入成功)<br />success:false(輸入錯誤)
登出|120.114.134.100/loginmember|GET|logout|logout:true(登出成功)<br />logout:false(登出有誤)
簽到積分+1|120.114.134.100<br />/login_sys/memberstate.php|_GET|mid|parameter:true(參數有傳成功),false(參數沒傳)
             <br />check:true(簽到成功)，false(10分鐘內已簽到)
             <br />account:會員的帳號
             <br />score:現在積分
             <br />now:現在時間date('Y-m-d H:i:s',(time()+7*3600))
             <br />lastCheckin:上次簽到時間
             <br />Checkin_time:簽到時間









