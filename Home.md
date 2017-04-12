Welcome to the android-joystick-test wiki!

# 無くしたものリスト

`MainAcitivity.java`

```java

//        layout_joystick.setOnTouchListener(new View.OnTouchListener() {
//            public boolean onTouch(View arg0, MotionEvent arg1) {
//                js.drawStick(arg1);
//                if(arg1.getAction() == MotionEvent.ACTION_DOWN
//                        || arg1.getAction() == MotionEvent.ACTION_MOVE) {
//                    textView1.setText("X : " + String.valueOf(js.getX()));
//                    textView2.setText("Y : " + String.valueOf(js.getY()));
//                    textView3.setText("Angle : " + String.valueOf(js.getAngle()));
//                    textView4.setText("Distance : " + String.valueOf(js.getDistance()));
//
//                    int direction = js.get8Direction();
//                    if(direction == JoyStick.STICK_UP) {
//                        textView5.setText("Direction : Up");
//                        if (joystickSignal != null) joystickSignal.setBackgroundResource(R.drawable.signal_up);
//                        Log.d("Action", "up");
//                    } else if(direction == JoyStick.STICK_UPRIGHT) {
//                        textView5.setText("Direction : Up Right");
//                    } else if(direction == JoyStick.STICK_RIGHT) {
//                        if (joystickSignal != null) joystickSignal.setBackgroundResource(R.drawable.signal_right);
//                        textView5.setText("Direction : Right");
//                    } else if(direction == JoyStick.STICK_DOWNRIGHT) {
//                        textView5.setText("Direction : Down Right");
//                    } else if(direction == JoyStick.STICK_DOWN) {
//                        if (joystickSignal != null) joystickSignal.setBackgroundResource(R.drawable.signal_down);
//                        textView5.setText("Direction : Down");
//                    } else if(direction == JoyStick.STICK_DOWNLEFT) {
//                        textView5.setText("Direction : Down Left");
//                    } else if(direction == JoyStick.STICK_LEFT) {
//                        if (joystickSignal != null) joystickSignal.setBackgroundResource(R.drawable.signal_left);
//                        textView5.setText("Direction : Left");
//                    } else if(direction == JoyStick.STICK_UPLEFT) {
//                        textView5.setText("Direction : Up Left");
//                    } else if(direction == JoyStick.STICK_NONE) {
//                        if (joystickSignal != null) joystickSignal.setBackgroundResource(0);
//                        textView5.setText("Direction : Center");
//                    }
//                } else if(arg1.getAction() == MotionEvent.ACTION_UP) {
//                    if (joystickSignal != null) joystickSignal.setBackgroundResource(0);
//                    textView1.setText("X :");
//                    textView2.setText("Y :");
//                    textView3.setText("Angle :");
//                    textView4.setText("Distance :");
//                    textView5.setText("Direction :");
//                }
//                return true;
//            }
//        });
```