# Elementlarni-dinamik-yaratish
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ismlar Ro'yxati</title>
</head>
<body>

    <h2>Ism qo'shish dasturi</h2>
    
    <!-- Matn kiritish oynasi va tugma -->
    <input type="text" id="nameInput" placeholder="Ismni kiriting...">
    <button id="addBtn">Qo'shish</button>

    <!-- Bo'sh ro'yxat -->
    <ul id="nameList"></ul>

    <!-- JavaScript faylini ulash -->
    <script src="app.js"></script>
</body>
</html>

/**
 * Loyiha: Ismlar Ro'yxati
 * Mavzu: createElement, appendChild, remove va click hodisasi
 */

// 1. HTML elementlarini o'zgaruvchilarga tutib olish
const nameInput = document.getElementById("nameInput");
const addBtn = document.getElementById("addBtn");
const nameList = document.getElementById("nameList");

// 2. Qo'shish tugmasiga click hodisasini biriktirish
addBtn.addEventListener("click", function() {
    // Input ichidagi matnni olish (bo'sh joylarni tozalab tekshirish ham mumkin)
    const inputValue = nameInput.value.trim();

    // Agar input bo'sh bo'lmasagina ishlaydi
    if (inputValue !== "") {
        // 3. Yangi <li> elementi yaratish
        let li = document.createElement("li");
        li.innerText = inputValue + " ";

        // 4. Yangi O'chirish tugmasini (<button>) yaratish
        let deleteBtn = document.createElement("button");
        deleteBtn.innerText = "X";

        // O'chirish tugmasiga click hodisasini berish (.remove() orqali o'chirish)
        deleteBtn.addEventListener("click", function() {
            li.remove();
        });

        // 5. "X" tugmasini <li> ichiga joylashtirish
        li.appendChild(deleteBtn);

        // 6. <li> ni <ul> ro'yxatining ichiga qo'shish
        nameList.appendChild(li);

        // 7. Input ichini tozalab qo'yish
        nameInput.value = "";
    }
});
