# QuickTest
## Features ของแอพฯ
* สามารถลงชื่อเข้าใช้ผ่านFacebook
* สามารถสร้างข้อสอบได้ (แบบปรนัย)
* สามารถแชร์ผลคะแนนของตน ไปยังFacebook
* สามารถทำข้อสอบของผู้อื่นได้
* สามารถแสดงคะแนนสอบของผู้อื่นได้ทั้งหมด
## ScreenShot
![](https://lh3.googleusercontent.com/7FXKb5SXOUmdi86Gj-oAbd4RcEa1KUrLaBUc_eCOElnAkY3sxDKQrDFQim75acrsKrr6BISjE1LvanZ59SS7JfNZnY9nzQQQ6JJc5QutVzyKT8OspctSJbhvIyHKV7sZ86y32dzVORn8Mn8zjXr2VmMD6yFivL36tbk4Qmv6RTTihvhUEFBcpM5jAEUBDicJ1Ais9EeV9CbUBr29lex9LxdcXEozmydpFEiXTTjFBJCBJc2WwMeIb4Ki_Qd_oJULPDR23FFiic_oCUSHeypNOD7Qc3981JaWncs0eYnkho2zQLnuU0tD1H8774SEzr6yDt9mbIe5XeV61qC3pQy9XV-GXItEIuaPuoQWY3yi6lZm3zaetotZiYYT0kZtO4_EFzo8bcqwHYHqI801JsifjaQYmmt3401p6Y8qvx5RxaAWG8HmR1zn32ybU1tsqJQQVkYL6nVZCvz_YDZNlYwZrddnuhtTauEqMKGlZ2pgSvwh8lZIKqEYTccfLKAu7NuYid9I3I_WosPr_Ztfn5OFfzl7x3Bjip4bX_si4b6dSLn0Tx7LMNGe1tDuYT4s=s910-w910-h804-no)

## API ที่ใช้
1. Facebook API
* ใช้สำหรับเข้าสู่ระบบ และเรียกชื่อผู้ใช้เพื่อจัดเก็บคะแนน
* [Facebook SDK for Android docs](https://developers.facebook.com/docs/android/)
* ตัวอย่างโค้ดที่ใช้

`

        loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {



            @Override
            public void onSuccess(LoginResult loginResult) {

                if (Profile.getCurrentProfile() == null) {
                    mProfileTracker = new ProfileTracker() {
                        @Override
                        protected void onCurrentProfileChanged(Profile oldProfile, Profile currentProfile) {

                            Intent intent = new Intent(LoginActivity.this,
                                    IndexActivity.class);
                            startActivity(intent);
                            finish();

                            mProfileTracker.stopTracking();
                        }
                    };
                } else {

                    Profile.getCurrentProfile();
                    Intent intent = new Intent(LoginActivity.this,
                            IndexActivity.class);
                    startActivity(intent);
                    finish();

                }

            }

            @Override
            public void onCancel() {
                Toast.makeText(LoginActivity.this, "Try Again",
                        Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(FacebookException error) {
                Toast.makeText(LoginActivity.this, "Error",
                        Toast.LENGTH_SHORT).show();
            }
        });`

2. Firebase API
* ใช้ Firebase Realtime Database เป็นฐานข้อมูลในการจัดเก็บชุดข้อสอบ และจัดเก็บคะแนนสอบ
* [Firebase Realtime Database docs](https://firebase.google.com/docs/database/)
* ตัวอย่างโค้ด

`public void addQuizToFirebase(Quiz quiz) {

        DatabaseReference mRootRef = FirebaseDatabase.getInstance().getReference();
        DatabaseReference mMessagesRef = mRootRef.child("quiz");
        mMessagesRef.push().setValue(quiz);

    }`

## APK
[QuickTest.APK](https://drive.google.com/file/d/1nx5UTLI02gonpz0gWxOfm3zFF7lLwF00/view)

## Video
* [Presentation](https://www.youtube.com/watch?v=tdHlI5k_HJU)
* [Review](https://www.youtube.com/watch?v=6TE_-bTW-uk)
* [Monkey Test](https://www.youtube.com/watch?v=0y55rI3i_W0)

## Play Store
* **comming soon**