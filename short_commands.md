<div dir="rtl">

## المحتويات
- [مستوى الوصول (0)](#access-level-0)
- [مستوى الوصول (2)](#access-level-2)
- [مستوى الوصول (3)](#access-level-3)
- [مستوى الوصول (4)](#access-level-4)
- [مستوى الوصول (5)](#access-level-5)
- [مستوى الوصول (6)](#access-level-6)
- [مستوى الوصول (7)](#access-level-7)
- [مستوى الوصول (8)](#access-level-8)
- [مستوى الوصول (9)](#access-level-9)

<a name="access-level-0"></a>
مستوى الوصول (0)
--------------
- `bot_uptime` - عرض مدة تشغيل البوت.
- `commands` - عرض  قائمة الأوامر.
<!-- - `film` - Search in www.kinopoisk.ru. Example:
```
film [id] film_id
film [search] film_name
```  -->
- `help` - نظام المساعدة.
- `idle` - وقت الخمول
<!-- - `inbase` - Your identification in global base. -->
- `lang` - عرض اللغة للمستخدم.
- `spell` - مدقق املائي. مثال: spell [ar|en] sentence
- `status` - عرض الحالة.
- `test` - التحقق من نشاط البوت.
- `whoami` - مستوى الوصول الخاص بك.
- `whois` - عرض مستوى الوصول والرتبة في الغرفة.
- `wtf` - عرض تفسير.

<a name="access-level-2"></a>
مستوى الوصول (2)
---------------
- `top` - عرض نشاط غرف الدردشة.

<a name="access-level-3"></a>
مستوى الوصول (3)
---------------
<!-- - `afor` - Show random aphorism from skio.ru -->
- `age` - عرض وقت بقاء المشارك في الغرفة.
<!-- - `age_split` - Show age of jid in conference splitted by nicks. -->
- `age_split` - عرض وقت بقاء المشارك في الغرفةِ.
- `agestat` - عرض مدة إحصائية للغرفة.
- `anek` - عرض حكاية عشوائية | المؤلف: ferym
<!-- - `bash` - Quote from bash.org.ru
```
bash [number]
``` -->
- `bt` - مترجم Bing.
<a dir="ltr">

```
bt [from_language] to_language text - ترجمة نص
bt list - قائمة للغات المتاحة للترجمة
bt info <reduction> - get info about language reduction
bt lang <expression> - get languages by expression
```
</a>

- `bugmenot` - البحث في bugmenot.com
- `calc` - آلة حاسبة.
- `calend` - البحث عن عطلة
<a dir="ltr">

```
calend [اسم العطلة/التاريخ]
calendar - التقويم. بدون معطيات يعرض التقويم للشهر الحالي.

calendar [شهر][عام][symbol_splitter]
```
</a>

- `caps` - عرض كابس و إصدار التطبيق.
- `city` - مدن و أماكن. أمثلة:
<a dir="ltr">

```
city add اسم-المكان
[latitude, longtitude] - إضافة مدينة إلى قاعدة البيانات
city del place-name - حذف مدينة من قاعدة البيانات
city search [عدد النتائج|مجموع النتائج] اسم-المكان - البحث عن المدينة
city map اسم-المكان - المدينة على الخريطة
city اسم-المكان - إحداثيات المدينة
clck - اختصار الرابط
```
</a>

- `coin` - طرة أو نقش
- `convert` - محول العملات
<a dir="ltr">

```
convert تحويل من الى العدد
convert list
```
</a>

- `define` - تفسير كلمة أو عبارة.
<a dir="ltr">

```
define word - تفسير عشوائي للكلمة أو العبارة
```
<!--
define N word - N-th define of word or phrase
define a-b word - from a to b defines of word or phrase
```
-->
</a>

- `dfn` - وضع تفسير لكلمة أو لعبارة.
<a dir="ltr">

```
dfn word=definition - تذكر definition مثل word
dfn word= - إزالة تفسير word
```
</a>

- `disco` - اكتشاف الخدمات.
<a dir="ltr">

```
disco server.tld - طلب معلومات حول السيرفر
disco conference.server.tld [body [size]] - البحث عن اسم في قائمة الغرف وعرض حجم النتائج
disco room@conference.server.tld [body [size]] - البحث عن اسم في غرفة وعرض حجم النتائج.
```
</a>

- `disco_raw` - اكتشاف الخدمات.
<a dir="ltr">

```
disco_raw server.tld - طلب معلومات حول السيرفر
disco_raw conference.server.tld [body [size]] - البحث عن اسم في قائمة الغرف وعرض حجم النتائج
disco_raw room@conference.server.tld [body [size]] - البحث عن اسم في غرفة وعرض حجم النتائج.
```
</a>

- `dist` - المسافة بين المدن.
<a dir="ltr">

```
dist search city [عدد المدن]
dist المدينة1 - المدينة2
```
</a>

- `dns` - محلل DNS.
- `domain_info` - المجال / عنوان IP معلومات WHOIS.
- `domain_info_raw` - المجال / عنوان IP معلومات WHOIS.
- `dpi` - آلة حاسبة DPI.
<a dir="ltr">

```
dpi <width height size>
```
</a>

- `drink` - البحث عن عطلة
<a dir="ltr">

```
drink [اسم العطلة/التاريخ]
```
</a>

- `dumpz` - نشر نص أو كود على سيرفر مخصص لمشاركته بسهولة.
<a dir="ltr">

```
dumpz text - نشر نص عادي ،
dumpz [sh|c|html|py|php|css|sql|cpp] - نشر مع تمييز النص
```
</a>

- `flibusta` - البحث عن الكتب والمؤلفين على flibusta.net.
<a dir="ltr">

```
flibusta [-a المؤلف] [-t العنوان] [-n عدد النتائج]
```
</a>

- `gcalc` - آلة حاسبة Google
<!-- - `gdfn` - Set global definition. -->
<a dir="ltr">

```
gdfn word=definition - تذكر definition مثل word
gdfn word= - إزالة تفسير word
```
</a>

- `gdict` - قاموس Google
<a dir="ltr">

```
gdict [from_language] to_language word
```
</a>

- `gis` - توقعات الطقس (مختصر). Courtesy Gismeteo.Ru | http://www.gismeteo.ru
- `gis+` - توقعات الطقس (كاملة). Courtesy Gismeteo.Ru | http://www.gismeteo.ru
- `godville` - معلومات عن بطل من Godville.net.
<a dir="ltr">

```
godville [last|stat|extstat|inv|quest] username
```
</a>

- `google` - البحث في غوغل
<!-- - `header` - Show net header -->
- `here` - عرض قائمة المشاركين في الغرفة
- `horo` - الأبراج.
<a dir="ltr">

```
horo list - عرض دولاب الأبراج.
horo date - عرض مواعيد الأبراج. | المؤلف: ferym
```
</a>
<!--
- `ibash` - اقتباس من ibash.org.ru
<a dir="ltr">

```
ibash [number]
```
</a>
-->

- `isdown` - التحقق من عمل الموقع
- `issue` - مشاكل
<a dir="ltr">

```
issue [[[show|pending|accept|reject|delete|done] id] reason] - الإجراءات مع المشكلة
issue *tag1 *tag2 some text - add issue `some text` with tags tag1 and tag2
```
</a>

<!-- - `ithap` - Quote from ithappens.ru
```
ithap [number]
``` -->
- `jc` - عرض معلومات حول غرفة في jc.jabber.ru
<a dir="ltr">

```
jc [address]
```
</a>

- `juick` - مدونة مصغرة http://juick.com
<a dir="ltr">

```
juick [msg][#]post - عرض المشاركة
juick tags [user] - عرض العلامات الشائعة
juick search [text] - بحث
juick [user] @username - عرض رسائل المستخدم
```
</a>

<!-- - `karma` - Karma.
```
karma [show] nick
karma top+|- [count]
For change karma: nick: +1
nick: -1
``` -->
- `known` - عرض تغيرات القاب المستخدم.
<a dir="ltr">

```
known <nick>
[count|all]
```
</a>

<!-- - `last` - Last scrobled track
- `lastfriends` - Last friends
- `lastloved` - Last loved tracks
- `lastneighbours` - Last neighbours
- `lastplaylist` - Last playlist
- `lasttracks` - Last scrobled tracks -->
- `life` - معلومات عن حياتك. مثال: <a dir="ltr"> life dd.mm.yy [hour:min:sec] </a>
- `mac` - عرض بائع الجهاز عن طريق mac
<!-- - `md5` - Calculate phrase md5 sum. -->
- `memo` - يرسل  لك رسالة عند الانضمام التالي
- `new` - آخر سجل تحديث VCS
- `oboobs` - عرض صورة عشوائية من oboobs.ru
- `obutts` - عرض صورة عشوائية من obutts.ru
- `oracle` - نبوءة أوراكل. مثال: <a dir="ltr"> oracle your_answer?</a>
- `phone` - معلومات حول رمز هاتف مدينة أو رمز DEF أو البحث عن رمز للمدينة.
- `ping` - بينغ - وقت الرد. يمكنك استخدام بينغ مع شخص في الغرفة أو حساب شخص أو سيرفر أو ترانسبورت.
- `ping_old` - بينغ - وقت الرد. يمكنك استخدام بينغ مع شخص في الغرفة أو حساب شخص أو سيرفر أو ترانسبورت.
- `poem` - قصيدة مضحكة
- `poke` - أمر “نكزة”
<a dir="ltr">

```
poke nick - يقول عبارة عشوائية للمشارك
عناصر التحكم متاحة فقط لمالك البوت:
poke show - عرض قائمة العبارات
poke add phrase - إضافة عبارة
poke del phrase_number - حذف العبارة.
```
</a>

- `prefix` - تعيين بادئة الأمر. استخدم "none" لتعطيل البادئة
- `private` - إعادة توجيه إخراج الأوامر الى الخاص.
- `psto` - مدونات مصغرة http://psto.net
<a dir="ltr">

```
psto [#]post[/[from_comment][-][to_comment]] - عرض المشاركة
```
</a>

- `public` - إعادة توجيه إخراج الأوامر الى العام.
<!-- - `qr` - QR-code generator -->
- `quote` - إقتباس من الإنترنت. أمثلة:
<a dir="ltr">

```
quote list - قائمة المصادر
quote [<key> [number|text]]
```
</a>

- `sayto` - أمر "قل لـ".
<a dir="ltr">

```
sayto jid|nick message - إذا انضم الحساب أو اللقب الى الغرفة ، البوت يرسل الرسالة. تحفظ الرسائل 14 يومًا ، بعد ذلك أن لم يتم إرسال الرسالة يتم حذفها.
```
</a>

- `seen` - عرض وقت الانضمام / المغادرة.
- `seen_split` - عرض وقت الانضمام / المغادرة بواسطة جزء من الاسم.
- `sokr` - مختصرات.
<a dir="ltr">

```
أمثلة: sokr abbr, sokr 6 abbr, sokr 3-7 abbr
```
</a>

- `stats` - إحصائيات المشتركين في السيرفر.
- `svn` - عرض سجل svn.
<a dir="ltr">

```
svn [http://]url [limit] - عرض النسخ الأخيرة الحد
svn [http://]url rXXX - عرض نسخة XXX
```
</a>

<!-- - `talkers` - Show local talkers -->
- `tasteometer` - الأذواق الموسيقية
<!-- - `time` - Client side time.
- `time_old` - Client side time.
- `time_old_raw` - Client side time + raw time format.
- `time_raw` - Client side time + raw time format. -->
- `tinyurl` - مختصر روابط
- `tld` - البحث عن منطاق TLD المجال.
- `to_date` - حساب عدد الأيام للتاريخ المطلوب ، إذا كان التاريخ هو يوم العطلة ، سيتم عرض عنوان العطلة.
<a dir="ltr">

```
Supported date formats: dd.mm.yyyy, dd.mm, dd.mm.yy, yyyy.mm.dd
Supported splitters: ,-.:/\
todate 05.09
todate 5/9/2010
```
</a>

- `todate` - حساب عدد الأيام للتاريخ المطلوب.
<a dir="ltr">

```
تنسيقات التاريخ المدعومة: dd.mm.yyyy, dd.mm, dd.mm.yy, yyyy.mm.dd
الفواصل المدعومة: ,-.:/\
todate 05.09 before New year remained
todate 5/9/2010 before New year remained
```
</a>

- `topalbums` - أفضل الألبومات
- `topartists` - كبار الفنانين
- `toptags` - العلامات
- `toptracks` - أهم المقاطع الصوتية
- `tr` - مترجم.
<a dir="ltr">

```
tr [from_language] to_language text - ترجمة نص
tr list - قائمة للغات المتاحة للترجمة
tr info <reduction> - get info about language reduction
tr lang <expression> - get languages by expression
```
</a>

<!-- - `train` - Train schedules by Yandex. Example: train city1 - city2 -->
- `translate` - مترجم translate.ru
<a dir="ltr">

```
translate [from_language] to_language text - ترجمة نص
translate list - قائمة للغات المتاحة للترجمة
translate info <reduction> - get info about language reduction
translate lang <expression> - get languages by expression
```
</a>

<!-- - `true` - Check truth of expession. -->
- `turn` - تحويل النص من تخطيط إلى آخر.
- `uptime` - مدّة تشغيل السيرفر أو الحساب.
- `valid` - التحقق من رموز اللغات المختلفة في اللقب.
- `vcard_raw` - استعلام عن معلومات vCard.  تجعل قاعدة اختصارات الأوامر قادرة على الحصول على احتياجات منمعلومات الاستعلام.
<a dir="ltr">

```
vcard_raw [nick] - الاستعلام عن المعلومات العامة
vcard_raw nick
show - إظهار الحقول المتاحة
vcard_raw nick
[field:name|field:name] - عرض الحقول المطلوبة من vcard.
```
</a>

- `ver` - عرض النسخة.
- `ver+` - عرض النسخة مع الكابس.
- `when` - عرض وقت الانضمام لأول مرة الى الغرفة.
- `whenstat` - عرض إحصائي لوقت الانضمام لأول مرة الى الغرفة.
- `whowas` - عرض قائمة المشتركين لليوم الأخير
- `wiki` - البحث في ويكيبيديا
<!-- - `wot` - World of Tanks - info about user. Usage: wot nick [tank] -->
<!-- - `wtfall` - All definitions of word.
- `wtfcount` - Definitions count.
- `wtff` - Show definition with nick and date.
- `wtfnames` - List of definitions in conference.
<a dir="ltr">

```
wtfnames [all|global|import]
```
</a>

- `wtfp` - Show definition in private.
<a dir="ltr">

```
wtfp word
[nick]
```
</a>

- `wtfrand` - Random definition from base.
- `wtfsearch` - Search in definitions base. -->
- `www` - عرض صفحة الويب.
<a dir="ltr">

```
www [count (0 for all)] regexp
[http://]url - page after regexp
www [http://]url - without html tags
```
</a>

- `wz` - الطقس حسب رمز المطار. نسخة محسنة.
- `wzs` - الطقس حسب رمز المطار. نسخة مختصرة.
- `wzsearch` - بحث عن الطقس عن طريق الرمز ، المدينة ، البلد.
- `wzz` - الطقس حسب رمز المطار. النسخة الكاملة.
- `xep` - بحث XEP (بروتوكولات امتداد XMPP)
- `youtube` - البحث في يوتيوب
- `zalgo` - ترجمة Zalgo

<a name="access-level-4"></a>
مستوى الوصول (4)
---------------
- `bomb` - لعبة القنبلة الفكاهية!
- `clients` - عرض إحصائي لنسخ التطبيقات عند توفرها.
<a dir="ltr">

```
clients [total|global|all[ short][ os]] [string]
```
</a>

- `clients_old` - عرض إحصائي لنسخ التطبيقات عند توفرها.
<a dir="ltr">

```
clients [total|global|all[ short][ os]] [string]
```
</a>

<!-- - `features` - Show features of object
- `gtalkers` - Show global talkers -->
- `hashbody` - عرض تجزئة الوجود (presence-hash) للقب
- `invite` - إرسال دعوة إلى الغرفة.
<a dir="ltr">

```
invite nick|jid
[reason]
```
</a>

- `msgtoadmin` - إرسال رسالة إلى صاحب البوت
<a dir="ltr">

```
msgtoadmin text
```
</a>

<!-- - `net_ping` - Net Ping.
<a dir="ltr">

```
net_ping ip|domain
```
</a> -->

- `paste` - لصق نص ما على سيرفر البوت
- `pmlock` - رفض تلقي الرسائل في الخاص من المشتركين غير المنتسبين
- `port` - التحقق من نشاط المنفذ
<a dir="ltr">

```
port server port1 [port2 ...]
```
</a>

- `res` - دون معطيات يعرض أول 10 موارد لجميع الغرف ، حيث يوجد البوت.
<a dir="ltr">

```
مع المعطيات - البحث في قاعدة الموارد
count - عدد النتائج.
```
</a>

- `rss_search` - بحث RSS/ATOM

<a name="access-level-5"></a>
مستوى الوصول (5)
---------------
- `ppaste` - لصق نص ما على السيرفر

<a name="access-level-6"></a>
مستوى الوصول (6)
--------------
- `dig` - أمر dig
- `findhash` - عرض الغرفة واللقب عن طريق تجزئة الوجود (presence-hash)
- `host` - أمر host
- `info` - معلومات منوعة عن البوت.
- `nslookup` - البحث عن البيانات في DNS
- `psay` - أمر "قل". البوت يرسل النص الذي يأتي بعد الأمر الى المشترك في الخاص.
<a dir="ltr">

```
psay <nick>
text
```
</a>

- `say` - أمر "قل". البوت يرسل في الغرفة النص الذي يأتي بعد الأمر.
- `serv` - بدون معطيات يعرض جميع السيرفرات التي انضمت إلى الغرف ، حيث يوجد البوت
<a dir="ltr">

```
مع المعطيات - يبحث في قاعدة السيرفرات
count - عدد النتائج.
```
</a>

- `watcher` - التحكم في نشاط الاتصال.
- `where` - عرض غرف البوت.
- `where+` - عرض غرف البوت.

<a name="access-level-7"></a>
مستوى الوصول (7)
---------------
- `acl` - قائمة الإجراءات.
<a dir="ltr">

```
acl show - عرض قائمة الإجراءات
acl del [/silent] item -  حذف عنصر من القائمة
acl [/time] [/silent] msg|prs|role|aff|nick|jid|jidfull|res|age|ver|vcard|all [sub|exp|cexp] النمط الأمر - تنفيذ الأمر حسب الشرط
المتغيرات المسموحة في الأوامر: ${NICK}, ${JID}, ${SERVER}, ${EXP}, ${/EXP}
sub = فرعي, exp = تعبير نمطي, cexp = تعبير نمطي حساس
تنسيق الوقت هو /number+identificator. s = ثانية, m = دقيقة, d = يوم, w = أسبوع, M = شهر, y = عام. only one identificator allowed!
```
</a>

- `alias` - الاختصارات.
<a dir="ltr">

```
alias add|add_global new=old
alias del|del_global|show text
```
</a>

- `ban` - فصل مشترك.
- `ban_past` - فصل مشترك.
- `banjid` - فصل مشترك بواسطة الحساب.
- `clear` - تنظيف مخفي لرسائل الغرفة.
- `config` - إعدادات البوت في الغرفة.
<a dir="ltr">

```
config [show[ status]|help][ item]
```
</a>

- `cron` - تنفيذ الأمر بشكل دوري. يستخدم تنسيق الوقت من نوع يونيكس.
<a dir="ltr">

```
cron [once] [anonim|silent] * * * * *
command
```
</a>

- `inadmin` - البحث في قائمة المشرفين في الغرفة.
- `inban` - البحث في قائمة المفصولين في الغرفة.
- `inmember` - البحث في قائمة أعضاء الغرفة.
- `inowner` - البحث في قائمة مالكي الغرفة.
- `kick` - طرد مشترك.
- `member` - منح عضوية.
- `member_past` - منح عضوية.
- `memberjid` - منح عضوية.
- `moderator` - منح إشراف.
- `none` - إزالة انتماء المشترك.
- `none_past` - إزالة انتماء المشترك.
- `nonejid` - إزالة انتماء المشترك.
- `participant` - تغيير الدور لمشارك.
- `rss` - أخبار:
<a dir="ltr">

```
rss show - show current.
rss add url time mode - إضافة أخبار.
rss del url - حذف أخبار.
rss get url feeds mode - الحصول على الأخبار الحالية.
rss new url feeds mode - الحصول على الأخبار غير المقروءة فقط.
rss clear - حذف كل الأخبار في الغرفة الحالية.
rss all - عرض كل الأخبار في جميع الغرف.

url - رابط قناة rss/atom. يمكن ضبطه دون http://
time - وقت التحديث. الرقم + كود الوقت. h - ساعة ، m - دقيقة. يسمح فقط بكود واحد.
feeds - عدد الرسائل لتلقيها. 10 كحد أقصى.
mode - وضع تلقي الرسائل. full - الرسائل كاملة تماما, head - الرؤوس فقط, body - فقط نص الرسالة.
مع نهاية -url سيتم عرض الأخبار مع الرابط.
```
</a>

- `sayjid` - إرسال رسالة إلى حساب
<a dir="ltr">

```
 sayjid jid message.
```
</a>

- `seenjid` - عرض وقت الانضمام / المغادرة + حساب المشترك.
- `seenjid_split` - عرض وقت الانضمام / المغادرة + حساب المشترك محدد بلقب.
- `tban` - الحظر المؤقت.
<a dir="ltr">

```
tban show|del [jid] - عرض/حذف المحظور مؤقتا
tban nick
timeD|H|M|S
```
</a>

- `reason` - حظر مشترك لوقت معين مع السبب.
- `th` - إحصائي سلاسل العمليات
- `topic` - تحديد موضوع الغرفة.
- `unban` - إلغاء حظر المستخدم.
- `unbanjid` - إلغاء حظر المستخدم بواسطة الحساب.
- `visitor` - سحب حق التحدث.
- `whereis` - البحث عن لقب في غرف السيرفر
- `whereis` - البحث عن لقبك على سيرفر الغرفة الحالية
<a dir="ltr">

```
whereis nick - البحث عن لقبك على سيرفر الغرفة الحالية
whereis nick
[conference.]server.tld - البحث عن لقب على سيرفر server.tld
```
</a>

<a name="access-level-8"></a>
مستوى الوصول (8)
---------------
- `backup` - حفظ / استعادة نسخة احتياطية لإعدادات البوت في الغرفة.
<a dir="ltr">

```
backup show|now|restore
show - عرض النسخ الاحتياطية المتوفرة
now - حفظ نسخة اختياطية للغرفة الحالية
restore name_conference - استعادة الإعدادات اسم الغرفة في الغرفة الحالية
```
</a>

- `comm` - تمكين / تعطيل الأوامر.
<a dir="ltr">

```
comm - عرض الأوامر المعطلة
comm on command - تمكين الأمر
comm off command1[ command2 command3 ...] - تعطيل أمر واحد او اكثر
```
</a>

- `global_ban` - الحظر الكلي. متاح فقط لمالك الغرفة.
<a dir="ltr">

```
global_ban del - إزالة الغرفة من قائمة الحظر,
global_ban add - إضافة غرفة الى قائمة الحظر,
global_ban <jid> - حظر حساب في جميع الغرف ، حيث البوت برتبة مدير.
```
</a>

- `reban` - تنظيف قائمة المفصولين. استبدال حسابات مختلفة على نفس السيرفر مع حساب سيرفر واحد
<a dir="ltr">

```
reban <count>
```
</a>

- `setnick` - تغيير لقب البوت. متاح فقط لصاحب الغرفة.

<a name="access-level-9"></a>
مستوى الوصول (9)
--------------
- `activity` - عرض نشاط الغرف.
- `answers` - استيراد / تصدير بيانات قاعدة الإجابات.
<a dir="ltr">

```
answers import [filename] - استيراد من الملف
answers export [filename] - تصدير إلى ملف
```
</a>

- `blacklist` - إدارة القائمة السوداء للغرف.
<a dir="ltr">

```
blacklist add|del|show|clear
blacklist add|del room@conference.server.tld - إضافة | إزالة عنوان الغرفة من القائمة السوداء
blacklist show - عرض القائمة السوداء
blacklist clear - تنظيف القائمة السوداء
```
</a>

- `bot_ignore` - القائمة السوداء.
<a dir="ltr">

```
bot_ignore show
bot_ignore add|del jid
```
</a>

- `bot_owner` - قائمة أصحاب البوت.
<a dir="ltr">

```
bot_owner show
bot_owner add|del jid
```
</a>

- `ddos` - تجاهل مؤقت مع كشف هجمات ddos.
<a dir="ltr">

```
ddos [show|del jid]
```
</a>

- `error` - عرض الأخطاء.
<a dir="ltr">

```
error [number|clear]
```
</a>

- `exec` - تنفيذ كود خارجي.
- `glook` - البحث عن مستخدم في الغرف التي يكون فيها البوت. يعرض أيضًا حساب المستخدم
- `gsay` - إرسال رسالة الى جميع الغرف ، حيث يوجد البوت.
- `hide` - إخفاء غرفة.
<a dir="ltr">

```
hide [add|del|show] [room@conference.server.tld]
```
</a>

- `join` - إرسال البوت الى غرفة.
<a dir="ltr">

```
join room[@conference.server.ru[/nick]]
[password]
```
</a>

- `juick_post` - ارسال رسالة الى المدونة في juick.com
- `leave` - سحب البوت من غرفة.
<a dir="ltr">

```
leave room[@conference.server.ru[/nick]]
```
</a>

- `limit` - تعيين حد الرسالة المؤقتة.
- `log` - تسجيل أحداث الغرفة.
<a dir="ltr">

```
log [add|del|show][ room@conference.server.tld]
```
</a>

- `look` - البحث عن مستخدم في الغرف التي يكون فيها البوت.
- `plugin` - نظام المكونات الإضافية.
<a dir="ltr">

```
plugin show|local
plugin add|del name
```
</a>

- `psto_post` - ارسال رسالة الى المدونة في psto.net
- `quit` - ايقاف تشغيل البوت. يمكنك تحديد السبب.
- `rejoin` - إعادة الانضمام للغرف.
<a dir="ltr">

```
rejoin room[@conference.server.ru[/nick]]
[password]
```
</a>

- `restart` - إعادة تشغيل البوت. يمكنك تحديد السبب.
- `search` - البحث في قاعدة الحسابات الداخلية.
- `set_locale` - تغيير لغة البوت.
<a dir="ltr">

```
set_locale en|ru|ua|ar
```
</a>

- `sh` - تنفيذ أمر في الشل.
- `sh_silent` - تنفيذ أمر في الشل دون إخراج النتيجة.
- `soft_update` - تحديث ضعيف من VCS.
- `spy` - التحقق من نشاط الغرفة
<a dir="ltr">

```
spy add <conference>[ u<number>][ m<number>] - add conference to list. u - count users, m - count message per night. At default At least one condition - the bot will leave the conference
spy del <conference> - remove conference from list
spy show - show active monitoring.
```
</a>

- `syslogs` - عرض سجلات نظام البوت.
<a dir="ltr">

```
syslogs [number of records] [text]
```
</a>

- `syslogs_search` - البحث في سجلات نظام البوت.
<a dir="ltr">

```
syslogs_search <regexp>
[date regexp]
```
</a>

- `troll` - تكرار الرسالة في الخاص.
<a dir="ltr">

```
troll nick
[text]
[number]
```
</a>

- `update` - تحديث من VCS. يمكنك تحديد السبب.
<!-- - `wwtf` - Information about definition commiter. -->