Acunetix (আপনি “Accuntex” লিখেছেন) Kali Linux-এ ইনস্টল করার সঠিক ও আইনী উপায় নিচে দেওয়া হলো।
গুরুত্বপূর্ণ সতর্কতা:
Acunetix একটি পেইড কমার্শিয়াল সফটওয়্যার। ক্র্যাকড/পাইরেটেড ভার্সন ব্যবহার করা অবৈধ এবং নিরাপত্তা ঝুঁকিপূর্ণ। শুধুমাত্র অফিসিয়াল ট্রায়াল বা লাইসেন্সড ভার্সন ব্যবহার করুন।
১. অফিসিয়াল ট্রায়াল/লাইসেন্স ডাউনলোড

Acunetix অফিসিয়াল সাইট এ যান।
ট্রায়াল রিকোয়েস্ট করুন অথবা লাইসেন্স কিনুন।
Linux ভার্সনের .sh ইনস্টলার ডাউনলোড করুন (সাধারণত acunetix_xx.x.xxxx_x64.sh নামে আসে)।

২. Kali-তে ইনস্টলেশন স্টেপস
Bash# সিস্টেম আপডেট
sudo apt update && sudo apt upgrade -y

# প্রয়োজনীয় ডিপেন্ডেন্সি (সাধারণত লাগে)
sudo apt install -y libxdamage1 libgtk-3-0 libasound2 libnss3 libxss1 libx11-xcb1 libxcb-dri3-0 libgbm1 libdrm2 libxshmfence1 bzip2

# ইনস্টলারকে এক্সিকিউটেবল করুন
chmod +x acunetix_*.sh

# ইনস্টল চালান
sudo ./acunetix_*.sh
ইনস্টলেশনের সময়:

License Agreement-এ YES দিন।
Hostname সেট করুন (সাধারণত kali বা 127.0.0.1)।
Admin ইমেইল ও পাসওয়ার্ড সেট করুন (এটাই লগইন ক্রেডেনশিয়াল হবে)।

৩. সার্ভিস স্টার্ট/স্টপ
Bash# স্ট্যাটাস চেক
sudo systemctl status acunetix
# অথবা
sudo service acunetix status

# স্টার্ট
sudo systemctl start acunetix
# অথবা
sudo service acunetix start

# স্টপ
sudo systemctl stop acunetix
৪. ব্রাউজারে ড্যাশবোর্ড ওপেন
ইনস্টলেশন শেষ হলে ব্রাউজারে যান:
texthttps://127.0.0.1:3443
অথবা
texthttps://localhost:3443
অথবা
texthttps://kali:3443

সার্টিফিকেট ওয়ার্নিং আসবে → Advanced → Proceed ক্লিক করুন।
ইনস্টলেশনের সময় যে ইমেইল ও পাসওয়ার্ড দিয়েছিলেন সেটা দিয়ে লগইন করুন।

টিপস

প্রথমবার লগইন করার পর লাইসেন্স অ্যাক্টিভেট করতে হবে (ট্রায়াল হলেও)।
পোর্ট ডিফল্টভাবে 3443।
যদি অ্যাক্সেস না হয়, ফায়ারওয়াল চেক করুন বা সার্ভিস রিস্টার্ট করুন।

আপনার কাছে অফিসিয়াল ইনস্টলার আছে কি? থাকলে আরও নির্দিষ্ট সাহায্য করতে পারি।openvas kivabe kalite install korbo?Kali Linux-এ OpenVAS (এখন GVM / Greenbone Vulnerability Manager) ইনস্টল করার সহজ ও সঠিক উপায়:
১. সিস্টেম আপডেট করুন
Bashsudo apt update && sudo apt full-upgrade -y
২. GVM (OpenVAS) ইনস্টল করুন
Bashsudo apt install gvm -y
(অথবা sudo apt install openvas -y — দুটোই একই প্যাকেজ ইনস্টল করে)
৩. সেটআপ চালান (সবচেয়ে গুরুত্বপূর্ণ ধাপ)
Bashsudo gvm-setup

এই কমান্ডটি অনেক সময় নেয় (ইন্টারনেট স্পিড অনুসারে ৩০ মিনিট থেকে ১-২ ঘণ্টা)।
শেষে যে admin পাসওয়ার্ড দেখাবে সেটা অবশ্যই কপি করে রাখুন (এটাই লগইন পাসওয়ার্ড)।

৪. সেটআপ চেক করুন
Bashsudo gvm-check-setup
যদি সব ঠিক থাকে তাহলে দেখাবে:
It seems like your GVM-xx.xx.x installation is OK.
৫. সার্ভিস স্টার্ট করুন
Bashsudo gvm-start
৬. ব্রাউজারে ড্যাশবোর্ড ওপেন করুন
texthttps://127.0.0.1:9392
অথবা
texthttps://localhost:9392

সার্টিফিকেট ওয়ার্নিং আসবে → Advanced → Accept the Risk and Continue ক্লিক করুন।
Username: admin
Password: gvm-setup এর সময় যেটা দেখিয়েছিল সেটা।


প্Kali Linux-এ OpenVAS (এখন GVM / Greenbone Vulnerability Manager) ইনস্টল করার সহজ ও সঠিক উপায়:
১. সিস্টেম আপডেট করুন
Bashsudo apt update && sudo apt full-upgrade -y
২. GVM (OpenVAS) ইনস্টল করুন
Bashsudo apt install gvm -y
(অথবা sudo apt install openvas -y — দুটোই একই প্যাকেজ ইনস্টল করে)
৩. সেটআপ চালান (সবচেয়ে গুরুত্বপূর্ণ ধাপ)
Bashsudo gvm-setup

এই কমান্ডটি অনেক সময় নেয় (ইন্টারনেট স্পিড অনুসারে ৩০ মিনিট থেকে ১-২ ঘণ্টা)।
শেষে যে admin পাসওয়ার্ড দেখাবে সেটা অবশ্যই কপি করে রাখুন (এটাই লগইন পাসওয়ার্ড)।

৪. সেটআপ চেক করুন
Bashsudo gvm-check-setup
যদি সব ঠিক থাকে তাহলে দেখাবে:
It seems like your GVM-xx.xx.x installation is OK.
৫. সার্ভিস স্টার্ট করুন
Bashsudo gvm-start
৬. ব্রাউজারে ড্যাশবোর্ড ওপেন করুন
texthttps://127.0.0.1:9392
অথবা
texthttps://localhost:9392

সার্টিফিকেট ওয়ার্নিং আসবে → Advanced → Accept the Risk and Continue ক্লিক করুন।
Username: admin
Password: gvm-setup এর সময় যেটা দেখিয়েছিল সেটা।


প্রয়োজনীয় কমান্ডগুলো একসাথে





























কাজকমান্ডস্টার্টsudo gvm-startস্টপsudo gvm-stopসেটআপ চেকsudo gvm-check-setupফিড আপডেটsudo gvm-feed-updateপাসওয়ার্ড চেঞ্জsudo runuser -u _gvm -- gvmd --user=admin --new-password=নতুনপাসওয়ার্ডে
