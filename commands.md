<div dir="rtl">

## المحتويات
- [أوامر البوت](#bot-commands)
- [قوائم الإجراءات (acl)](#action-lists)
	<!-- - [أمثلة](#acl-examples)
	- [روابط مفيدة](#useful-links) -->
- [الأخبار (rss)](#news-rss)
	<!-- - [مثال](#rss-examples) -->
- [الإعدادات (config)](#settings-config)
	<!-- - [أمثلة](#settings-examples)
	- [وصف لعناصر الإعدادات](#description-of-the-config-elements) -->
- [الاختصارات (alias)](#abbreviations-alias)
	<!-- - [أمثلة](#alias-examples)
	- [اختصارات مفيدة](#useful-alias) -->

<a name="bot-commands"></a>
أوامر البوت
------------
البوت لديه الكثير من الأوامر والقائمة تنمو باستمرار. يمكن الحصول على قائمة أوامر البوت المتاحة بمستوى الوصول الحالي باستخدام الأمر **commands**. تحتوي معظم الأوامر على مساعدة، والتي يمكن طلبها بواسطة <a dir="ltr"> **help <الأمر, أو جزء من وصف الأمر>**</a> ، ولكن هناك أوامر معقدة يصعب فهم مبادئ التشغيل الخاصة بها بواسطة وصف موجز.

<a name="action-lists"></a>
قوائم الإجراءات - acl.
----------------------
يوفر هذا الأمر القدرة على تخصيص الإجراءات لأحداث معينة في الغرفة ، على سبيل المثال ، لجزء من رسالة أو لإصدار مشارك معين.
* `acl show` - عرض قائمة الإجراءات
* `acl del [access_level] [/silent] item` - إزالة عنصر من القائمة
* `acl [access_level] [/time] [/silent] event_type [sub|exp|cexp] pattern command` - تنفيذ الأمر حسب الشرط

نوع الحدث هو واحد من هذه القائمة: `msg`, `prs`, `prs_change`, `prs_join`, `role`, `role_change`, `role_join`, `aff`, `aff_change`, `aff_join`, `nick`, `nick_change`, `nick_join`, `all`, `all_change`, `all_join`, `jid`, `jidfull`, `res`, `age`, `ver`, `vcard`. وصف لأنواع الأحداث أدناه.

باستخدام الشرطة المائلة ، تبدأ المفاتيح الإضافية:

<a dir="ltr"> `/time`</a> - ضبط عمر القاعدة. في نهاية هذا الوقت ، سيتم حذف القاعدة تلقائيًا في الحدث التالي ، وهو مناسب لنوع القاعدة. في هذه الحالة ، يكون "time" هو الرقم + المعرف. بحيث يكون المعرّف واحدًا مما يلي:

- `s` - ثواني
- `m` - دقائق
- `d` - أيام
- `w` - أسابيع
- `M` - أشهر
- `y` - سنوات

فمثلا: <a dir="ltr"> `/10h`</a> - 10 ساعات أو <a dir="ltr"> `/1w`</a> - 1 أسبوع. يمكنك فقط استخدام معرف واحد!

<a dir="ltr"> `/silent`</a> - إذا أضفت أو أزلت بنجاح ، فلا تعرض المحتويات الكاملة للإجراء ، ولكن الإجابة ببساطة بـ تم. يتم إجراء هذا المفتاح لإنشاء اختصارات ACL. يكفي ببساطة للإبلاغ عن التنفيذ الناجح.

`access_level` - مستوى الوصول الذي سيتم تنفيذ هذه القاعدة من أجله.

ثم يتبع وصف نوع الحدث:

- `msg` - رسالة
- `prs` - أي رسالة حالة
- `prs_change` - أي رسالة حالة ، باستثناء الرسالة عند دخول الغرفة
- `prs_join` - رسالة الحالة عند دخول الغرفة
- `role` - أي تواجد مع دور المشارك (زائر ، مشارك ، مشرف)
- `role_change` - تغيير دور المشارك ، باستثناء عند دخول الغرفة
- `role_join` - دور المشارك عند دخول الغرفة
- `aff` - أي تواجد مع انضمام المشارك (none ، عضو ، مدير ، مالك)
- `aff_change` - تغيير الانضمام ، باستثناء عند دخول الغرفة
- `aff_join` - انضمام المشارك عند دخول الغرفة
- `nick` - أي تواجد بلقب
- `nick_change` - تغيير اللقب ، باستثناء اللقب عند دخول الغرفة
- `nick_join` - اللقب عند دخول الغرفة
- `jid` - الحساب بدون ريزورس
- `jidfull` - الحساب مع ريزورس
- `res` - ريزورس
- `age` - وقت بقاء المشارك في الغرفة
- `ver` - الإصدار
- `vcard` - الـ vCard الخاص بالمشترك
- `all` - أي من الأحداث المذكورة أعلاه
- `all_change` - أي من الأحداث المذكورة أعلاه ، باستثناء أحداث الدخول الى الغرفة
- `all_join` - أي من الأحداث المذكورة أعلاه فقط عند الدخول الى الغرفة

التالي هو وصف لنوع العينة:

- `sub` فرعية
- `exp` هو تعبير نمطي
- `cexp` هو تعبير نمطي حساس لحالة الأحرف
- `=` - تطابق صارم
- `>`, `<`, `>=`, `<=` - هذه الشروط متوفرة فقط لأحداث الوقت

التالي هو أي أمر من أوامر البوت مع مستوى وصول يصل إلى 7. يمكنك استخدام المعطيات داخل الأمر:

- <a dir="ltr"> `${NICK}`</a> - لقب المشارك الذي جاء منه الحدث
- <a dir="ltr"> `${JID}`</a> - حساب المشارك
- <a dir="ltr"> `${SERVER}`</a> - السيرفر الخاص بحساب المشارك
- <a dir="ltr"> `${EXP}`</a> تعبير نمطي <a dir="ltr"> `${/EXP}`</a> - تمرير المعطيات قطع عن طريق التعبير النمطي

<a name="acl-examples"></a>
### أمثلة
الرد على العبارة التي تحتوي على كلمة "hello":
<div dir="ltr">

```
acl msg sub Hello say ${NICK}: أهلا بك
```
</div>
لطرد المشاركين بريزورس QIP:
<div dir="ltr">

```
acl res cexp ^QIP$ kick ${NICK}
QIP غير مسموح به هنا
```
</div>
عرض إصدار المشارك ، إذا كان في الغرفة أقل من دقيقة:
<div dir="ltr">

```
acl age < 60 ver ${NICK}
```
</div>
يبلغ أن المشارك بـ (مستوى الوصول 3) يخفي الإصدار الخاص به:
<div dir="ltr">

```
acl 3 ver sub Error say ${NICK} يخفي نسخته!
```
</div>
إلغاء تصويت المشتركين (حق التحدث) بـ (مستوى الوصول 3) مع وجود vCard فارغ:
<div dir="ltr">

```
acl 3 vcard empty visitor ${NICK}
املأ الـ vCard وأعد الانضمام!
```
</div>
التنبيه إلى أن المشارك بـ (مستوى الوصول 3) لديه صورة فقط في الـ vCard:

<div dir="ltr">

```
acl 3 vcard exp ^PHOTO:image/[a-z]{2,10},\ [.kmg0-9]+b$ say ${NICK} لديه صورة فقط في الـ vCard!
```
</div>

**هام!** إذا كانت الغرفة تحتوي على إجراء على إصدار التطبيق ، كما في المثال ، ففي قاعدة البيانات ، سيتم تسجيل معلومات الإصدار تلقائيًا. سيعرض الأمر seen إصدار المشارك بدون تحديد النظام. سيعرض الأمر seenjid النسخة كاملة.

### روابط مفيدة
- [مقالة](http://www.ibm.com/developerworks/ru/library/l-regexp_1/index.html?S_TACT=105AGX99&S_CMP=GR01) جيدة عن التعبير النمطي.
- وصف التعابير النمطية على [ويكيبيديا](https://ar.wikipedia.org/wiki/تعبير_نمطي).
- [أداة](http://www.gskinner.com/RegExr/) لاختبار التعبير النمطي.

<a name="news-rss"></a>
الأخبار: rss
---------
يمكن أن يعرض البوت أخبار RSS / ATOM في الغرف وفقًا لجدول زمني. تنسيق الأمر rss:

- `rss show` - عرض الاشتراكات الحالية.
- `rss add url time mode` - إضافة اشتراك.
- `rss del url` - حذف الاشتراك.
- `rss get url feeds mode` - الحصول على الأخبار الحالية.
- `rss new url feeds mode` - الحصول على الأخبار غير المقروءة فقط.
- `rss clear` - حذف كل الأخبار في الغرفة الحالية.
- `rss all` - عرض كل الأخبار في جميع الغرف.

بحيث:

- `url` - عنوان قناة rss. يمكن ضبطه بدون <a dir="ltr">http://</a>
- `time` - وقت تحديث القناة. رقم + مؤشر الزمن. h - ساعات ، m - دقائق. يسمح بمؤشر واحد فقط.
- `feeds` - عدد الرسائل لتلقيها. ليس أكثر من 10 قطع.
- `mode` وضع تلقي الرسائل. full - الرسائل كاملة تماما ، head - الرؤوس فقط ، body - فقط نص الرسالة. مع نهاية - url ، سيتم عرض الأخبار مع الرابط.

<a name="rss-examples"></a>
### مثال

<div dir="ltr">

```
rss add bash.org.ru/rss 1h full-url
```
</div>

<a name="settings-config"></a>
الإعدادات: config
----------------
يحتوي البوت على الكثير من الإعدادات. تنقسم الإعدادات إلى مجموعتين - الإعدادات العامة والإعدادات لغرفة معينة. الإعدادات العامة للبوت متاحة لمالكها من خلال مراجعة الخدمات ، أو ad-hoc ، أو حساب البوت في القائمة للتحكم عن بُعد. إعدادات الغرفة متاحة للمشاركين بمستوى وصول 7 على الأقل ، أيضًا من خلال نظرة عامة على الخدمات ، [ad-hoc](http://isida.dsy.name/wiki/ad-hoc) أو التحكم عن بعد في إعدادات الغرفة، أو من خلال أمر config.

<div dir="ltr">

```
config [show[ status]|help][ item]
```
</div>

<a name="settings-examples"></a>
### أمثلة
عرض قائمة الإعدادات:

<div dir="ltr">

```xml
<xnamed> config show
<iSida> Elements are available: autoturn, bomb, bomb_action, bomb_action_level, bomb_fault, bomb_fault_persent,
	bomb_idle, bomb_random, bomb_random_active, bomb_random_active_timer, bomb_random_timer,
	bomb_random_timer_persent, bomb_random_timer_skip_persent, bomb_reason, bomb_timer, bomb_wire,
	censor, censor_action_member, censor_action_non_member, censor_custom, censor_custom_rules,
	censor_warning, clear_answer, flood, karma_action, karma_action_1ban, karma_action_2kick,
	karma_action_3visitor, karma_action_4none, karma_action_5participant, karma_action_6member,
	karma_action_7moderator, karma_action_reason, karma_hard, karma_limit, karma_limit_size,
	make_stanza_jid_count, muc_filter, muc_filter_adblock, muc_filter_adblock_prs, muc_filter_adblock_prs_raw,
	muc_filter_adblock_raw, muc_filter_blacklist, muc_filter_blacklist_rules_jid, muc_filter_blacklist_rules_nick,
	muc_filter_censor, muc_filter_censor_prs, muc_filter_censor_prs_raw, muc_filter_censor_raw,
	muc_filter_deny_hash, muc_filter_deny_hash_list, muc_filter_hash, muc_filter_hash_action,
	muc_filter_hash_action_current, muc_filter_hash_action_time, muc_filter_hash_ban_by_rejoin,
	muc_filter_hash_ban_by_rejoin_timeout, muc_filter_hash_ban_server_by_rejoin,
	muc_filter_hash_ban_server_by_rejoin_exception, muc_filter_hash_ban_server_by_rejoin_notify_jid,
	muc_filter_hash_ban_server_by_rejoin_rejoins, muc_filter_hash_ban_server_by_rejoin_timeout,
	muc_filter_hash_events, muc_filter_hash_time, muc_filter_large, muc_filter_large_nick,
	muc_filter_large_status, muc_filter_match, muc_filter_newbie, muc_filter_newbie_time, muc_filter_newline,
	muc_filter_newline_count, muc_filter_newline_msg, muc_filter_newline_msg_count, muc_filter_raw_percent,
	muc_filter_reduce_spaces_msg, muc_filter_reduce_spaces_prs, muc_filter_rejoin, muc_filter_repeat,
	muc_filter_repeat_prs, muc_filter_whitelist, parse_define, smiles, url_title
```
</div>

عرض حالة العنصر:

<div dir="ltr">

```xml
<xnamed> config flood
<iSida> Flood: smart
```
</div>

عرض الخيارات المتاحة لتخصيص العنصر:

<div dir="ltr">

```xml
<xnamed> config flood items
<iSida> Available elements: off, random, smart,
```
</div>
عرض حالة جميع الإعدادات:
<div dir="ltr">

```xml
<xnamed> config show status
<iSida> Current Status: 
[bomb] - Bomb. Allow the distribution of bombs: on
[bomb_action] - Bomb. Action in the explosion: drive out
...
[url_title] - Show link headers: off
```
</div>

### وصف لبعض العناصر
يتزايد عدد الإعدادات باستمرار وقد لا يتطابق مع القائمة أدناه:

**إعدادات فلتر الغرفة**
- `muc_filter` - تمكين / تعطيل الفلتر
- `muc_filter_adblock` - نوع الإجراء عند الإعلان في الرسالة
- `muc_filter_adblock_prs` - نوع الإجراء عند الإعلان في رسالة الحالة
- `muc_filter_censor` - إجراءات الرقابة على كلمات غير مرغوبة في الرسالة
- `muc_filter_censor_prs` - إجراءات الرقابة على كلمات غير مرغوبة في رسالة الحالة أو اللقب
- `muc_filter_large` - نوع الإجراء على الرسالة الطويلة
- `muc_filter_large_nick` - نوع الإجراء على لقب طويل
- `muc_filter_large_status` - نوع الإجراء على حالة طويلة
- `muc_filter_match` - نوع الإجراء عند تكرار النص داخل الرسالة
- `muc_filter_rejoin` - منع الدخول المتكرر
- `muc_filter_repeat` - نوع الإجراء عند تكرار الرسالة
- `muc_filter_repeat_prs` - نوع الإجراء عند إرسال الحالات بشكل متكرر

يمكن العثور على مزيد من المعلومات حول فلتر الغرفة [هنا](muc-filter) .

<!-- **Settings for the bomb-joke**
- `bomb` - Allow the distribution of bombs in this conference
- `bomb_action` - Action in the explosion of a bomb
- `bomb_fault` - Allowing a percentage of bombs that do not explode
- `bomb_fault_persent` - Percentage of non-working bombs
- `bomb_idle` - The participant's silence time in seconds, after which he can not be given a bomb
- `bomb_random` - Allow a random user to issue a bomb
- `bomb_random_active` - Random bombs only in an active conference
- `bomb_random_active_timer` - Time in seconds, during which the conference is considered active
- `bomb_random_timer` - Time in seconds between random bombs
- `bomb_random_timer_persent` - Time accuracy between random bombs in percent
- `bomb_random_timer_skip_persent` - Percentage of non-random bomb installations
- `bomb_reason` - The reason for the action in the explosion
- `bomb_timer` - Bomb timer in seconds
- `bomb_wire` - Number of wires at the bomb -->

**اعدادات اخرى**
- `censor` - تمكين / تعطيل المراقب العام
- `censor_action_member` - فرض الرقابة على الأعضاء الدائمين
- `censor_action_non_member` - فرض رقابة على الأعضاء غير الدائمين
- `censor_warning` - توبيخ المدراء عندما يرسلون كلمات غير مرغوبة
- `clear_answer` - تنبيهات التنظيف حول البداية والنهاية كرسالة أو حالة
- `flood` - تفعيل الرد الآلي
<!-- - `parse_define` - Search for messages "what is an expression?" and display responses via google define -->
- `url_title` - عرض عناوين الروابط
<!-- - `hard_karma` - Hard binding to command syntax when changing karma -->

<a name="abbreviations-alias"></a>
الاختصارات: alias
--------------------
يهدف الأمر alias إلى إنشاء أوامر بديلة تعتمد على الأوامر الموجودة ، ويمثل بجانب أمر acl ، مجموعة جيدة إلى حد ما لتوسيع وظيفة البوت.

تنسيق الأمر:
- `alias add aa = bb` - تنفيذ الأمر bb عند كتابة الأمر aa
- `alias del aa` - إزالة الاختصار aa
- <a dir="ltr"> `alias show [text]`</a> - عرض كل الاختصارات أو ما شابه النص

داخل الاختصار ، يمكنك تمرير المعطيات:
- <a dir="ltr"> `%*`</a> - تمرير جميع المعطيات كما هي
- <a dir="ltr"> `%N`</a> - نقل رقم المتغير N ، الترقيم من الصفر
- <a dir="ltr"> `%{reduce}*`</a> - إزالة المسافات في البداية والنهاية وتمرير المعطيات
- <a dir="ltr"> `%{reduceall}*`</a> - إزالة المسافات في البداية والنهاية والمسافات المكررة داخل النص وتمرير المعطيات
- <a dir="ltr"> `%{unused}*`</a> - إرسال المعطيات غير المستخدمة

يجب أيضًا مراعاة أنه في الاختصارات ، يتم تحديد الأمر القابل للتنفيذ بدون بادئة (prefix) ، بالإضافة إلى تنفيذ الاختصار بدون بادئة.

<a name="alias-examples"></a>
### أمثلة
أمر التنظيف:
<div dir="ltr">

```
alias add نظف=clear %{reduce}*
```
</div>
أمر سحب حق التحدث التلقائي للمشارك:
<div dir="ltr">

```
alias add !avisitor=acl /%1 /silent jid %0 visitor ${NICK}
%{unused}*
```
</div>

تنفيذ الأمر
<div dir="ltr">

```
!avisitor name@server.tld 1h so it is necessary!
```
</div>

<a name="useful-alias"></a>
### اختصارات مفيدة
<!-- SMS price per short number:
<div dir="ltr">

```
alias add !smscost=www <div id='info'>.*<p>(.*)</p>
smscost.ru/number/%0
```
</div> -->
آخر تحديث على موقع البوت:
<div dir="ltr">

```
alias add !latest=www <li>(.*)<li>
isida-bot.com
```
</div>
اختصار فصل نسخة بـ (مستوى الوصول 4):
<div dir="ltr">

```
alias add فصل نسخة=acl 4 /silent ver sub %* ban ${NICK}‏
هذا الإصدار محظور
```
</div>
اختصار منع الرسائل في الخاص من المشاركين غير المنتسبين:
<div dir="ltr">

```
alias add اغلاق=pmlock on
```
</div>