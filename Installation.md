<div dir="rtl">

التنصيب
-------
### المتطلبات
كل شيء بسيط إلى حد كبير.

البرامج التالية مطلوبة لتنصيب isida:

* [python](http://python.org/download/releases/2.7.3/) >= 2.7 < 3.x
* [git-core](http://git-scm.com/downloads) >= 1.7.1 or subversion* >= 1.6.12
* [postgresql](http://www.postgresql.org/download/) >= 8.4 or mysql* >= 5.1
* [openssl](http://www.openssl.org/source/) >= 1.0.0e
* [python-psycopg2](http://pypi.python.org/pypi/psycopg2) >= 2.4.2 or mysqldb-python* <a dir="ltr"> (libpq-dev و python-dev قد يكون مطلوبًا أيضًا)</a>
* [python-crontab](http://pypi.python.org/pypi/crontab/.12) >= 0.12
* pysqlite3 من توزيعة البايثون الحالية

**لا ينصح بهذا الخيار**

مثال على كيفية بناء و تنصيب البايثون:

<a dir="ltr">

```bash
... # build and install the dependencies first
wget http://python.org/ftp/python/2.7.3/Python-2.7.3.tar.bz2
tar xjf Python-2.7.3.tar.bz2
cd Python-2.7.3
./configure && make -j4 && sudo checkinstall
```
</a>

**قبل محاولة بناء البايثون يجب عليك تنصيب تبعياته**

<!-- **Warning!**
* Some FreeBSD builds have a pared-down version of python with pared-down sqlite3. If this is your case, you'll have to install py-sqlite3 from ports.
* To build Python under FreeBSD apply this patch first
* Bot only works with Python 2.7
* In order for bot to fully work a Linux/BSD system is required. Other options are not supported. -->

تنصيب البوت
-----------

<a dir="ltr">

```bash
git clone git://github.com/xnamed/isida4.git isida
```
</a>
سيتم إنشاء مجلد باسم isida يحتوي على أحدث إصدار من البوت.

إعدادات البوت
--------------
<a dir="ltr">

في مجلد isida/settings اعد تسمية الملف demo_config.py إلى config.py وعدله:
```python
Settings = {
'nickname': 	u'<bot nickname goes here>',			# لقب البوت
'jid':		u'isida-jabber-bot@domain.tld/isida-bot',	# حساب البوت
'password':	u'********',					# كلمه السر
'status':	u'online',					# حالة البوت chat|online|away|xa|dnd
'priority':	0,						# الاولوية
'message':	u'I am an infernal piece of software'}		# رسالة الحالة

SuperAdmin	= u'aaa@bbb.ru'					# حساب مالك البوت
defaultConf	= u'room@conference.server.tld'			# الغرفة
prefix		= u'_'						# بادئة لأوامر
msg_limit	= 2048						# حد طول الرسالة
```
</a>
<!--
قد تساعدك الإعدادات الإضافية التالية إذا كنت بحاجة إلى تتبع برنامج البوت. (القيم المذكورة أدناه هي القيم الافتراضية لتشغيل البوت بشكل منتظم)
```python
#ignore_owner		= True	# لا ينفذ الأوامر المعطلة لمالك البوت
#halt_on_exception	= True	# الخروج من عملية البوت عند الحصول على خطأ
#debug_xmpppy		= True	# وضع تتبع الـ xmpppy
#debug_console		= True	# طباعة إجراءات بوت في وضع وحدة التحكم
#database_debug		= True	# PostgreSQL وضع تتبع الـ PostgreSQL
CommandsLog		= True	# Logging bot's commands
#thread_type		= None	# Threads type: thread/threading. Default value is threading
#ENABLE_TLS		= False # Forced TLS deactivating
```
-->
إعدادات قاعدة البيانات:
<a dir="ltr">

```python
base_type	= 'pgsql'	# نوع قاعدة البيانات: pgsql, mysql, sqlite3
base_name	= 'isidabot'	# اسم قاعدة البيانات
base_user	= 'isidabot'	# مستخدم قاعدة البيانات
base_host	= 'localhost'	# مضيف قاعدة البيانات
base_pass	= '******'	# كلمه سر قاعدة البيانات
base_port	= '5432'	# منفذ الاتصال. الافتراضي لـ postgresql 5432, لـ mysql 3306
```
</a>
لا تقم بتغيير الإعدادات الأخرى في إعدادات البوت ، ما لم تكن متأكدًا مما تفعله.

**تحذير!** تتطلب بعض إصدارات mysqldb-python تعيين المنفذ كقيمة عددية (أي بدون علامات اقتباس). مثال:

<a dir="ltr">

```python
base_port	= 3306
```
</a>
<!--
**Warning!**  SQLite3 and MySQL modes are currently being tested. Different problems might exist. Bug reports on these modes are welcome.-->

**تحذير!**  تتوفر العديد من إعدادات البوت عبر أوامر ad-hoc أو عبر اكتشاف الخدمات.

الإجراءات اللازمة لتشغيل البوت
------------------------------
يجب عليك اتباع هذه الخطوات لإعداد البوت:

* إنشاء قاعدة البيانات في PostgreSQL أو MySQL أو SQLite3 ؛
* استيراد البيانات ونسخها الى PostgreSQL أو MySQL أو SQLite3.

### الإجراءات لـ PostgreSQL:
<a dir="ltr">

```bash
su postgres						# تغيير المستخدم الى postgres
createuser -P isidabot					# إنشاء مستخدم مع كلمة مرور
createdb isidabot -E UTF8 -T template0			# إنشاء قاعدة بيانات تحتوي على ترميز UTF8 من نموذج template0
psql -U isidabot isidabot -f scripts/pgsql.schema	# إنشاء الجداول
psql -U isidabot isidabot -f data/db/defcodes.dump	# استيراد البيانات ونسخها
psql -U isidabot isidabot -f data/db/dist.dump
psql -U isidabot isidabot -f data/db/gis.dump
psql -U isidabot isidabot -f data/db/wz.dump
exit							# العودة إلى استخدام البوت
```
<!-- psql -U isidabot isidabot -f data/db/ru_alias.dump	# import dump with global aliases in Russian if needed -->

</a>

**هام!** بعد إنشاء قاعدة البيانات واستيراد عمليات التفريغ ، يُنصح بتنظيف قاعدة البيانات من التكرارات باستخدام الأمر التالي:

<a dir="ltr">

```bash
psql -U isidabot isidabot -f pgsql_remove_duplicates.schema
```
</a>

**هام!** إذا كنت تحصل على خطأ في المصادقة عند محاولة الاتصال بـ CheckgreSQL راجع صفحة [التعليمات](FAQ.md)

### الإجراءات لـ SQLite3:
<a dir="ltr">

```bash
cat scripts/sqlite3.schema | sqlite3 data/sqlite3.db	# إنشاء الجداول
cat data/db/defcodes.dump | sqlite3 data/sqlite3.db	# استيراد البيانات ونسخها
cat data/db/dist.dump | sqlite3 data/sqlite3.db
cat data/db/gis.dump | sqlite3 data/sqlite3.db
cat data/db/wz.dump | sqlite3 data/sqlite3.db
```
<!-- cat data/db/ru_alias.dump | sqlite3 data/sqlite3.db	# import dump with global aliases in Russian if needed -->

</a>

### الإجراءات لـ MySQL:
<a dir="ltr">

```bash
mysql -u isidabot
SOURCE scripts/mysql.schema	# إنشاء الجداول
SOURCE data/db/defcodes.dump	# استيراد البيانات ونسخها
SOURCE data/db/dist.dump
SOURCE data/db/gis.dump
SOURCE data/db/wz.dump
```
<!-- SOURCE data/db/ru_alias.dump	# import dump with global aliases in Russian if needed -->

</a>

تشغيل البوت
------------
<a dir="ltr">

```bash
cd isida
sh launch.sh &
```
</a>

**تحذير!** لاحظ الرمز & في أمر التشغيل

استكشاف الأخطاء وإصلاحها
------------------------
يمكن حل معظم المشاكل بعد قراءة الويكي وتحديث البوت إلى أحدث نسخة :wink:

يمكنك التحديث عن طريق تنفيذ الأمر التالي في مجلد البوت:

<a dir="ltr">

```bash
git pull
```
</a>

**عندما يتم تغيير رقم الإصدار ، على سبيل المثال ، من X.Y إلى X.Y+1 ، من الضروري قراءة الويكي قبل التحديث !!!**