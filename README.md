# PrafulWedding
Praful Weds Vedika

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wedding Invitation</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Baloo+Bhai+2:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #fefcfb;
            color: #4b5563;
        }
        .dancing-script {
            font-family: 'Dancing Script', cursive;
        }
        .marathi-font {
            font-family: 'Baloo Bhai 2', cursive;
        }
    </style>
</head>
<body class="min-h-screen">

    <!-- Main Invitation Container -->
    <div class="w-full max-w-4xl mx-auto py-8">

        <!-- Hero Section with Background Image -->
        <div class="relative h-screen flex flex-col items-center justify-center text-white text-center rounded-3xl overflow-hidden shadow-2xl" style="background-image: url('images/Mount\ abu\ suset.JPG'); background-size: cover; background-position: center; background-repeat: no-repeat;">
            <div class="absolute inset-0 bg-black bg-opacity-30"></div>
            <div class="relative z-10 p-4">
                <p class="text-xl md:text-2xl dancing-script font-semibold mb-2 marathi-font">आम्ही तुम्हाला लग्न समारंभासाठी आमंत्रित करत आहोत</p>
                <h1 class="text-5xl md:text-7xl dancing-script font-bold leading-tight marathi-font">प्रफुल्ल <span class="text-rose-300">♡</span>वेदिका</h1>
                <p class="text-xl md:text-2xl mt-4 italic marathi-font">एक नवीन सुरुवात</p>
            </div>
        </div>

        <!-- Countdown Timer Section -->
        <div class="bg-rose-50 rounded-3xl p-8 md:p-12 text-center my-10 shadow-lg">
            <h2 class="text-4xl dancing-script font-bold text-rose-500 mb-4 marathi-font">आमच्या लग्नाचा दिवस येत आहे</h2>
            <div class="flex justify-center space-x-4 md:space-x-8 text-gray-700">
                <div class="flex flex-col items-center">
                    <span id="days" class="text-4xl md:text-6xl font-bold">25</span>
                    <span class="text-sm md:text-base mt-1 marathi-font">दिवस</span>
                </div>
                <div class="flex flex-col items-center">
                    <span id="hours" class="text-4xl md:text-6xl font-bold">24</span>
                    <span class="text-sm md:text-base mt-1 marathi-font">तास</span>
                </div>
                <div class="flex flex-col items-center">
                    <span id="minutes" class="text-4xl md:text-6xl font-bold">60</span>
                    <span class="text-sm md:text-base mt-1 marathi-font">मिनिटे</span>
                </div>
                <div class="flex flex-col items-center">
                    <span id="seconds" class="text-4xl md:text-6xl font-bold">60</span>
                    <span class="text-sm md:text-base mt-1 marathi-font">सेकंद</span>
                </div>
            </div>
        </div>
        
        <!-- Wedding Details Section (Multiple Events) -->
        <div class="my-10">
            <h2 class="text-center text-4xl dancing-script font-bold text-gray-800 mb-8 marathi-font">लग्नाचे कार्यक्रम</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 text-center">
                <!-- Event 1: Ceremony -->
                <div class="bg-white rounded-3xl p-6 shadow-xl border border-gray-100">
                    <h3 class="text-3xl dancing-script font-semibold text-rose-500 mb-2 marathi-font">लग्न समारंभ</h3>
                    <p class="text-base text-gray-600 font-semibold marathi-font">१२ मे २०२६</p>
                    <p class="text-sm text-gray-500 marathi-font">दुपारी १२:३१ </p>
                    <p class="mt-4 text-sm text-gray-700 marathi-font">शिनोला वधू मंडप</p>
                    <p class="text-xs text-gray-500 marathi-font">शिलोना पुसद, यवतमाळ</p>
                    <a href="[https://maps.app.goo.gl/phFmeuVNj5jrHU957](https://maps.app.goo.gl/Xdn9G9ayVYTpAiXu5)" target="_blank" class="inline-block mt-4 bg-gray-200 text-gray-700 font-bold py-2 px-6 rounded-full hover:bg-gray-300 transition-colors duration-300 transform hover:scale-105 marathi-font">नकाशावर पहा</a>
                </div>
                <!-- Event 2: Reception -->
                <div class="bg-white rounded-3xl p-6 shadow-xl border border-gray-100">
                    <h3 class="text-3xl dancing-script font-semibold text-rose-500 mb-2 marathi-font">साडीचा नेम व प्रितीभोज</h3>
                    <p class="text-base text-gray-600 font-semibold marathi-font">११ मे २०२६</p>
                    <p class="text-sm text-gray-500 marathi-font">सकाळी ११:०० वाजल्यापासून</p>
                    <p class="mt-4 text-sm text-gray-700 marathi-font">रा. लोहारा</p>
                    <p class="text-xs text-gray-500 marathi-font">ता. पुसद जिल्हा यवतमाळ </p>
                    <a href="https://maps.app.goo.gl/hFGpiZSV6d4M5KkZ8" target="_blank" class="inline-block mt-4 bg-gray-200 text-gray-700 font-bold py-2 px-6 rounded-full hover:bg-gray-300 transition-colors duration-300 transform hover:scale-105 marathi-font">नकाशावर पहा</a>
                </div>
            </div>
        </div>

        <!-- Photo Gallery Section -->
        <div class="my-10 p-6">
            <h2 class="text-center text-4xl dancing-script font-bold text-gray-800 mb-8 marathi-font">आमचे सुंदर क्षण</h2>
            <div class="grid grid-cols-2 md:grid-cols-3 gap-4 rounded-3xl overflow-hidden shadow-xl">
                <img src="images/Mount abu pic.jpeg" alt="Gallery Photo 1" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
                <img src="images/Garden Ahm.JPG" alt="Gallery Photo 2" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
                <img src="images/Mount abu eye.jpg" alt="Gallery Photo 3" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
                <img src="images/Goa Sunset.jpeg" alt="Gallery Photo 4" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
                <img src="images/Gemini_Generated_Image_tomf27tomf27tomf.png" alt="Gallery Photo 5" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
                <img src="images/Mount abu skys.JPG" alt="Gallery Photo 6" class="w-full h-auto object-cover rounded-xl transform hover:scale-105 transition-transform duration-300">
            </div>
        </div>

       

        <!-- Footer / Closing Message -->
        <div class="text-center mt-12 mb-4 text-gray-500 italic text-sm">
            <p class="marathi-font">"आणि अशाप्रकारे आम्ही कायमचे एकत्र राहण्याचे वचन दिले."</p>
        </div>

        <!-- Social Media Links -->
        <div class="text-center mt-12">
            <h3 class="text-2xl dancing-script font-semibold text-gray-800 mb-4 marathi-font">आमच्याशी संपर्क साधा</h3>
            <div class="flex justify-center space-x-6">
            
            <!-- WhatsApp -->
            <a href="https://wa.me/9604710751" target="_blank" class="text-gray-600 hover:text-green-600 transition-colors duration-300 transform hover:scale-110">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512" class="w-8 h-8 fill-current">
                <path d="M380.9 97.1C339-4.7 211.5-31.7 120.1 39.6 49.3 95.9 19.2 191.4 48.3 278.1L16.6 480l205-54.1c87.4 29.4 183.3-.5 239.9-70.2 71.4-91.3 44.4-218.8-61.6-258.6zM224 408c-39.7 0-78.5-11.7-111-33.8l-7.9-5.3-66 17.4L58.3 323l-4.9-8.1C38.8 289 32 256.7 32 224 32 119 119 32 224 32c58.7 0 113.9 22.9 155.1 64 41.2 41.1 64.1 96.4 64.1 155.1C443.1 353 336.9 408 224 408zm92.6-138.6c-5-2.5-29.5-14.6-34.1-16.2-4.6-1.7-8-2.5-11.4 2.5s-13 16.2-15.9 19.6c-2.9 3.3-5.9 3.7-10.9 1.2-29.5-14.8-48.9-26.4-68.3-59.7-5.2-8.9 5.2-8.3 14.8-27.4 1.6-3.3.8-6.2-.4-8.7-1.2-2.5-11.4-27.5-15.6-37.7-4.1-10.2-8.3-8.7-11.4-8.9-2.9-.2-6.2-.2-9.6-.2s-8.7 1.2-13.3 6.2c-4.6 5-17.6 17.2-17.6 42.2s18 49 20.4 52.5c2.5 3.3 35.1 53.5 85 75.1 11.9 5.2 21.1 8.3 28.3 10.6 11.9 3.7 22.8 3.1 31.4 1.9 9.6-1.5 29.5-12.1 33.7-23.9 4.1-11.9 4.1-22 2.9-23.9-1.2-2.1-4.6-3.3-9.6-5.8z"/>
                </svg>
            </a>
        
            <!-- Instagram -->
            <a href="https://instagram.com/iamcr___" target="_blank" class="text-gray-600 hover:text-pink-600 transition-colors duration-300 transform hover:scale-110">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512" class="w-8 h-8 fill-current">
                <path d="M224.1 141c-63.6 0-114.9 51.3-114.9 114.9S160.5 370.9 224.1 370.9 339 319.6 339 256 287.7 141 224.1 141zm0 189.6c-41.2 0-74.7-33.5-74.7-74.7s33.5-74.7 74.7-74.7 74.7 33.5 74.7 74.7-33.5 74.7-74.7 74.7zm146.4-194.3c0 14.9-12 26.9-26.9 26.9s-26.9-12-26.9-26.9 12-26.9 26.9-26.9 26.9 12 26.9 26.9zm76.1 27.2c-1.7-35.7-9.9-67.3-36.2-93.5s-57.8-34.5-93.5-36.2c-36.9-2.1-147.6-2.1-184.5 0-35.7 1.7-67.3 9.9-93.5 36.2s-34.5 57.8-36.2 93.5c-2.1 36.9-2.1 147.6 0 184.5 1.7 35.7 9.9 67.3 36.2 93.5s57.8 34.5 93.5 36.2c36.9 2.1 147.6 2.1 184.5 0 35.7-1.7 67.3-9.9 93.5-36.2s34.5-57.8 36.2-93.5c2.1-36.9 2.1-147.6 0-184.5zM398.8 388c-7.8 19.6-22.9 34.7-42.5 42.5-29.4 11.7-99.2 9-132.3 9s-102.9 2.6-132.3-9c-19.6-7.8-34.7-22.9-42.5-42.5-11.7-29.4-9-99.2-9-132.3s-2.6-102.9 9-132.3c7.8-19.6 22.9-34.7 42.5-42.5 29.4-11.7 99.2-9 132.3-9s102.9-2.6 132.3 9c19.6 7.8 34.7 22.9 42.5 42.5 11.7 29.4 9 99.2 9 132.3s2.6 102.9-9 132.3z"/>
                </svg>
            </a>
        
            </div>
       </div>
  

    </div>

    <script>
        // Set the date we're counting down to
        const weddingDate = new Date("Nov 15, 2025 12:15:00").getTime();

        // Update the count down every 1 second
        const x = setInterval(function() {

            // Get today's date and time
            const now = new Date().getTime();
            
            // Find the distance between now and the count down date
            const distance = weddingDate - now;
            
            // Time calculations for days, hours, minutes and seconds
            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);
            
            // Display the result in the elements with their respective IDs
            document.getElementById("days").innerHTML = days;
            document.getElementById("hours").innerHTML = hours;
            document.getElementById("minutes").innerHTML = minutes;
            document.getElementById("seconds").innerHTML = seconds;
            
            // If the count down is finished, write some text 
            if (distance < 0) {
                clearInterval(x);
                document.getElementById("days").innerHTML = "00";
                document.getElementById("hours").innerHTML = "00";
                document.getElementById("minutes").innerHTML = "00";
                document.getElementById("seconds").innerHTML = "00";
            }
        }, 1000);
    </script>

</body>
</html>
