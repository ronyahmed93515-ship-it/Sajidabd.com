<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <title>মাল্টি-স্টোর হাব</title>
</head>
<body>
    <div id="store-content">
        <h1 id="store-title">স্বাগতম</h1>
        <p id="store-description">লোডিং হচ্ছে...</p>
    </div>

    <script>
        const stores = {
            'shop1.example.com': { title: 'আমার দোকান', desc: 'সেরা প্রোডাক্ট এখানে পাবেন।' },
            'shop2.example.com': { title: 'ফ্যাশন কর্নার', desc: 'নতুন সব কালেকশন।' }
        };

        const currentHost = window.location.hostname;
        const storeData = stores[currentHost] || { title: 'স্টোর', desc: 'এটি একটি সাব-ডোমেইন।' };

        document.getElementById('store-title').innerText = storeData.title;
        document.getElementById('store-description').innerText = storeData.desc;
    </script>
</body>
</html>
