# QuickTest
## Features ของแอพฯ
* สามารถลงชื่อเข้าใช้ผ่านFacebook
* สามารถสร้างข้อสอบได้ (แบบปรนัย)
* สามารถแชร์ผลคะแนนของตน ไปยังFacebook
* สามารถทำข้อสอบของผู้อื่นได้
* สามารถแสดงคะแนนสอบของผู้อื่นได้ทั้งหมด
## ScreenShot
![ScreenShot](https://lh3.googleusercontent.com/cOIJsBoV0Pf1yveHsiyFMbK-5dv_D4Cgn4pbBXgnIsegIc46wBcDOUsBzcEhiV1ssRMhIT90ehIsEoyVavZ2LVWpONAFwbdQac5PwNuAk_wb9mnCO7-GdShb5x2EkDtHM72CGJT8yHI97ARtzl65L-H1S5WozAe7XaMzzMIr_QjSCk4YAgseUE-7Zae5jsIvW5K3DwU02wzi90BfJ1BiQirrnNA9wGSRmm2HYvuYOq1qc7XFVeaHF9Q_JfiTAkPIOPKVUZfJhSapMQ9RUyK45jR7Uq4vEy6evvV9a4T7pdR-7b3klrv7qayU1ZuVb4e-Z2Qk-ckl5caNGHIB2lHeVdjD3cdURpDd7TapyaDc_FCuvlbHbA8jPGVlkCTOfnHQvk6-26azfieRYPfFuqB1dlsk2pepncrbiBEvQaoul6Z3KWSNssbicdRQfY1GN9pxRDhIspu0xt7Yt2YkgGXBqVN5Uw1Rrh6MCZZVt5peD7w3yeVUvNGcKZ99zpzyHm8ZGLcjW4vRQsDUzDaJH6Bkfg244umr6xV0_S2CCp1h3i0IcS3YcoXbB9LjKPas8Cj4C7ON2D9u-SKUz-b4EWeBGghmJomv3AtgGXLbQEu0=w910-h804-no)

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