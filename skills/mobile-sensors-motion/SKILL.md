# Mobile Sensors & Motion — حساسات الموبايل والحركة والمكان

Owner order 2026-12-20. Honest coverage: 50 GitHub repos catalogued at essence level from search results (stars/licence only where shown, otherwise `check` — verify before reuse); 50 methods distilled in own words from the sensor-fusion/PDR/sports literature those repos embody. No code copied or run; GPL/AGPL = essence only. This skill is for measuring location, speed, movement, imagining a map and moving on it, counting rounds/arrows, and per-session accuracy.

## الحقيقة الأولى (dead reckoning limits)
- الأكسيلروميتر لوحده ما يعرفش مكانك: تكامل التسارع مرتين = انحراف (drift) بيكبر مع مربع الزمن، وغلطة ميل صغيرة بتسرّب جاذبية كتسارع أفقي وهمي. أي خريطة من IMU بس هي خريطة نسبية قصيرة العمر.
- التركيبة الصح: IMU للحركة لحظة بلحظة + مرجع مطلق يصحح كل شوية (GPS بره، WiFi/BLE بصمة جوه، خطوة+اتجاه PDR، كاميرا VIO، أو نقطة معروفة يدوية).
- السرعة من IMU بس غير موثوقة بعد ثواني؛ السرعة الموثوقة: GPS Doppler، خطوات×طول خطوة، أو VIO.
- كل رقم يطلع للمستخدم لازم معاه درجة ثقة/عدم يقين، وكل جلسة تتقاس دقتها ضد حقيقة معروفة (رميات معدودة يدويًا، مسافة معلومة، نقطة بداية=نهاية).

## Best 50 methods — أفضل 50 طريقة
### Orientation & fusion (الاتجاه والدمج)
1. Complementary filter — جيرو سريع + أكسيلروميتر/ماجنيتوميتر بطيء، أرخص دمج.
2. Madgwick AHRS — gradient descent على quaternion، خفيف ودقيق.
3. Mahony AHRS — PI controller يصحح انحياز الجيرو، أرخص على MCU صغير.
4. VQF — فلتر اتجاه حديث بانحياز جيرو ورفض اضطراب مغناطيسي.
5. x-io Fusion — Madgwick مطوّر برفض تسارع/مغناطيس شاذ.
6. EKF orientation — حالة quaternion+انحياز، نموذج جيرو وقياس جاذبية/مغناطيس.
7. UKF — للأنظمة غير الخطية من غير Jacobian.
8. Kalman GPS+IMU — تنبؤ بالتسارع وتصحيح بـGPS كل ثانية.
9. Error-state KF — تصحيح أخطاء صغيرة حول حالة اسمية، معيار الملاحة.
10. Factor graph / IMU preintegration — دمج مؤجل بأثر رجعي، الأقوى والأتقل.
11. Rotation vector (Android) / CoreMotion fused — دمج نظام التشغيل جاهز، ابدأ بيه.
12. Linear acceleration sensor — تسارع من غير جاذبية من النظام، ما تحسبهاش بنفسك إلا للتعلم.
13. Gravity separation بالـlow-pass — تقدير جاذبية وطرحها لما مفيش حساس جاهز.
14. Magnetometer calibration (hard/soft iron) — معايرة بوصلة بشكل 8 قبل أي اتجاه.
15. Gyro bias estimation وقت السكون — صفر الجيرو وانت واقف، وجدّده كل وقفة.

### Location, map & movement (المكان والخريطة والحركة)
16. GPS/GNSS absolute fix — المرجع المطلق بره المباني.
17. GPS Doppler speed — سرعة أدق من فرق المواقع.
18. PDR (pedestrian dead reckoning) — خطوة × طول خطوة × اتجاه = مسار نسبي جوه.
19. Step detection بالذروات — قمم تسارع دورية بفاصل زمني أدنى.
20. Hardware step counter — عداد نظام التشغيل أوفر بطارية من الخام.
21. Step length estimation — من تردد الخطوة/ارتداد الجسم، معايرة شخصية بمسافة معلومة.
22. Heading من جيرو + تصحيح بوصلة — جيرو قصير المدى وبوصلة طويل المدى.
23. ZUPT — صفر السرعة عند كل وقفة/خطوة ثابتة يقتل الانحراف.
24. Map matching — إلصاق المسار بشبكة طرق/ممرات معروفة.
25. Particle filter + خريطة — جسيمات تموت عند الحيطان، موقع جوه مبنى.
26. WiFi fingerprinting — بصمة شبكات = غرفة/منطقة، تعلم آلي مصنّف.
27. BLE beacon multilateration — مسافة من قوة إشارة منارات معروفة المكان.
28. Barometer floor/altitude — فرق ضغط = دور/ارتفاع نسبي، عاير عند GPS.
29. VIO (visual-inertial odometry) — كاميرا+IMU = حركة نسبية دقيقة قصيرة.
30. SLAM + loop closure — خريطة ومكان معًا وتصحيح عند الرجوع لنقطة معروفة.
31. ARCore/ARKit motion tracking — VIO جاهز من النظام مع كشف أسطح.
32. Imagined map (خريطة متخيلة) — إحداثيات محلية x/y من نقطة بداية، سهم اتجاه، أثر مسار، من غير خريطة حقيقية؛ صرّح إنها نسبية.
33. Kalman smoothing للمسار — تنعيم بأثر رجعي بعد الجلسة لعرض نضيف.
34. Outlier gating — رفض قفزات GPS/مغناطيس الشاذة قبل الدمج.
35. Sensor batching + duty cycling — عينات مجمعة ونوم بينها لإنقاذ البطارية.

### Rounds, throws, arrows & accuracy (الراوندز والرمي والدقة)
36. Throw state machine — idle→throw spike→flight quiet→impact→return/settle = راوند.
37. Freefall detection — |a|≈0 أثناء الطيران الحر علامة رمية قوية.
38. Impact detection — قفزة حادة قصيرة = خبطة تارجت، بعتبة وهستيريسيس.
39. Hysteresis + debounce + cooldown — منع العد المزدوج والاهتزاز الكاذب.
40. Magnitude features — |a| و|ω| بدل المحاور، مستقل عن وضع الموبايل.
41. Jerk (مشتقة التسارع) — بداية حركة حادة أوضح من التسارع نفسه.
42. Template/DTW matching — مطابقة شكل إشارة رميتك المحفوظة.
43. Personal calibration — 3 رميات معروفة تضبط العتبات على إيدك وجهازك.
44. Manual correction learning — +1/-1 من المستخدم يعلّم العتبات، من غير ML تقيل.
45. Arrow/aim direction — اتجاه قبل الرمي من بوصلة+ميل، وسهم على الخريطة المتخيلة.
46. Throw speed estimate — تكامل تسارع الرمية قصير المدى مع تصحيح صفر قبل/بعد، تقدير معلن عدم يقينه.
47. Session accuracy protocol — 50 رمية معدودة يدويًا: precision/recall وعدّ صحيح % لكل جلسة.
48. Synthetic signal tests — إشارات مصنوعة بضوضاء تختبر آلة الحالات قبل أي جهاز حقيقي.
49. Confidence per event — كل راوند بدرجة ثقة، والضعيف يتعلم للمستخدم يراجعه.
50. Privacy/offline pipeline — خام الحساس على الجهاز، أحداث بس تتخزن/تتزامن، إذن عند الحاجة ومسح فوري.

## Best 50 GitHub repos — أفضل 50 ريبو (essence, check licence)
| # | Repo | Stars | Licence | Essence |
|---|---|---|---|---|
| 1 | xioTechnologies/Fusion | check | check | AHRS مرجعي برفض شذوذ |
| 2 | dlaidig/vqf | check | MIT | VQF بانحياز جيرو |
| 3 | Mayitzin/ahrs | check | check | 18 مقدّر اتجاه Python للمقارنة |
| 4 | PaulStoffregen/MadgwickAHRS | check | check | Madgwick صغير |
| 5 | PaulStoffregen/MahonyAHRS | check | check | Mahony أرخص |
| 6 | adafruit/Adafruit_AHRS | check | check | AHRS + معايرة أمثلة |
| 7 | CCNYRoboticsLab/imu_tools | check | BSD/GPL | فلاتر IMU ROS |
| 8 | jettify/uf-ahrs | check | check | Rust Mahony/Madgwick/VQF |
| 9 | rlabbe/filterpy | check | MIT | Kalman تعليمي قابل للتجربة |
| 10 | cra-ros-pkg/robot_localization | check | check | EKF/UKF GPS+IMU قياسي |
| 11 | balamuruganky/EKF_IMU_GPS | 213 | MIT | EKF GPS+IMU 15 حالة |
| 12 | manankharwar/fusioncore | check | Apache-2.0 | UKF 23 حالة ROS2 |
| 13 | rsasaki0109/kalman_filter_localization_ros2 | check | check | EKF + ZUPT + gating |
| 14 | borglab/gtsam | 3.8K | BSD | factor graph + preintegration |
| 15 | rpng/open_vins | 3,210 | GPL-3.0 | VIO بحثي MSCKF |
| 16 | schollz/find3 | 4,815 | MIT | بصمة WiFi/BLE جوه |
| 17 | dmsl/anyplace | check | MIT | ملاحة داخلية كاملة |
| 18 | SunXuehang/MEIO-Net | check | check | inertial odometry عصبي خفيف |
| 19 | Fixit-Davide/imu_zupt | check | check | ZUPT عملي |
| 20 | AaltoVision/ADVIO | check | check | داتا VIO موبايل للقياس |
| 21 | guillaume-chevalier/LSTM-Human-Activity-Recognition | check | MIT | تصنيف نشاط LSTM |
| 22 | mad-lab-fau/gaitmap | check | check | تحليل مشي IMU |
| 23 | matt002/gaitpy | check | MIT | سمات مشي سريرية |
| 24 | Cap-go/capacitor-pedometer | check | check | خطوات Capacitor |
| 25 | 0xf4b1/motionmate | check | check | عداد خطوات أندرويد |
| 26 | maplibre/maplibre-native | 2,357 | BSD-2 | خرائط vector GPU |
| 27 | osmandapp/OsmAnd | 6,189 | GPLv3 | خرائط وملاحة أوفلاين |
| 28 | organicmaps/organicmaps | 16k | Apache-2.0 | خرائط خصوصية أوفلاين |
| 29 | valhalla/valhalla | check | MIT | routing + map matching |
| 30 | graphhopper/graphhopper | 6.9k | Apache-2.0 | routing جافا/أندرويد |
| 31 | Project-OSRM/osrm-backend | 8.3k | BSD-2 | routing سريع OSM |
| 32 | google-ar/arcore-android-sdk | 5,260 | Apache-2.0* | ARCore motion tracking |
| 33 | HKUST-Aerial-Robotics/VINS-Mono | >2,000 | GPLv3 | VIO + loop closure |
| 34 | UZ-SLAMLab/ORB_SLAM3 | ~9k | GPLv3 | SLAM بصري-قصوري |
| 35 | AR-js-org/AR.js | 5,995 | MIT* | AR ويب موقعي |
| 36 | kylecorry31/Trail-Sense | 3,107 | MIT | بوصلة/بارومتر/ارتفاع أوفلاين |
| 37 | CompassMB/MBCompass | 621 | GPL-3.0 | بوصلة دمج حساسات |
| 38 | mbootsman/PeakPing | check | GPLv3 | ارتفاع GPS+بارومتر |
| 39 | Puara/puara-gestures-arduino | check | check | Impact + Freefall للرمي |
| 40 | kuehn-lars/CouchCourt | 7 | MIT | كشف سوينج DeviceMotion |
| 41 | OpenTracksApp/OpenTracks | 1,403 | Apache-2.0 | تتبع رياضي خصوصية |
| 42 | platypii/BASElineFlightComputer | 37 | MIT | GPS+بارومتر+تسارع Kalman |
| 43 | w3c/deviceorientation | check | check | مواصفة DeviceMotion |
| 44 | react-native-sensors/react-native-sensors | 938 | MIT | حساسات React Native |
| 45 | kenchris/sensor-polyfills | check | check | Generic Sensor polyfill |
| 46 | neXenio/BLE-Indoor-Positioning | check | Apache-2.0 | موقع BLE multilateration |
| 47 | AltBeacon/android-beacon-library | 3k | Apache-2.0 | منارات BLE قياسي |
| 48 | ESPresense/ESPresense | 1,617 | AGPL-3.0 | حضور/موقع BLE MQTT |
| 49 | KalebKE/FSensor | check | check | دمج حساسات Kotlin Multiplatform + GPS Kalman |
| 50 | maddevsio/mad-location-manager | check | MIT | موقع GPS+أكسيلروميتر أندرويد |

## Pipeline قانوني لأي فيتشر حركة
حساس خام (timestamp دقيق) → تنضيف/رفض شذوذ → دمج اتجاه → أحداث (راوند/خطوة/خبطة) → حالة (مكان/سرعة/اتجاه + عدم يقين) → عرض (خريطة/سهم/سكور) → قياس دقة جلسة ضد حقيقة معروفة → معايرة شخصية. أي خطوة من غير قياس = ادعاء.
