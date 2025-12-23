<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>محول الصور المطور إلى PDF</title>  
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>  
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Sortable/1.15.0/Sortable.min.js"></script>  
    <style>  
        :root { --primary: #4a90e2; --danger: #e74c3c; }  
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #f0f2f5; padding: 20px; color: #333; }  
        .container { max-width: 800px; margin: 0 auto; background: white; padding: 30px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); }  
        .upload-area { border: 2px dashed var(--primary); padding: 30px; border-radius: 10px; cursor: pointer; margin-bottom: 20px; transition: 0.3s; }  
        .upload-area:hover { background: #f0f7ff; }  
        #preview-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(120px, 1fr)); gap: 15px; margin-top: 20px; }  
        .img-card { position: relative; border: 1px solid #ddd; border-radius: 8px; overflow: hidden; background: #fff; cursor: grab; }  
        .img-card img { width: 100%; height: 120px; object-fit: cover; }  
        .remove-btn { position: absolute; top: 5px; right: 5px; background: var(--danger); color: white; border: none; border-radius: 50%; width: 25px; height: 25px; cursor: pointer; font-size: 12px; }  
        .controls { margin-top: 30px; border-top: 1px solid #eee; padding-top: 20px; }  
        select, button { padding: 12px 25px; border-radius: 8px; border: 1px solid #ddd; font-size: 16px; margin: 5px; }  
        button.main-btn { background: var(--primary); color: white; border: none; cursor: pointer; font-weight: bold; }  
        button.main-btn:disabled { background: #ccc; }  
    </style>  
</head>  
<body>  
  
<div class="container">  
    <h2>📄 محول الصور الذكي إلى PDF</h2>  
    <p>قم برفع الصور، رتبها كما تحب، ثم حمل الملف.</p>  
  
    <div class="upload-area" onclick="document.getElementById('fileInput').click()">  
        اضغط هنا لرفع الصور أو قم بسحبها وإفلاتها  
        <input type="file" id="fileInput" hidden multiple accept="image/*">  
    </div>  
  
    <div id="preview-list"></div>  
  
    <div class="controls">  
        <label>وضعية الصفحة:</label>  
        <select id="orientation">  
            <option value="p">عمودي (Portrait)</option>  
            <option value="l">أفقي (Landscape)</option>  
        </select>  
        <button class="main-btn" id="generateBtn" onclick="generatePDF()">حفظ كـ PDF</button>  
    </div>  
</div>  
  
<script>  
    const previewList = document.getElementById('preview-list');  
    const fileInput = document.getElementById('fileInput');  
    let imagesData = []; // لتخزين بيانات الصور  
  
    // تفعيل خاصية السحب والإفلات للترتيب  
    new Sortable(previewList, {  
        animation: 150,  
        ghostClass: 'blue-background-class'  
    });  
  
    fileInput.onchange = (e) => {  
        const files = Array.from(e.target.files);  
        files.forEach(file => {  
            const reader = new FileReader();  
            reader.onload = (event) => {  
                const div = document.createElement('div');  
                div.className = 'img-card';  
                div.innerHTML = `  
                    <button class="remove-btn" onclick="this.parentElement.remove()">✕</button>  
                    <img src="${event.target.result}" class="pdf-img">  
                `;  
                previewList.appendChild(div);  
            };  
            reader.readAsDataURL(file);  
        });  
    };  
  
    async function generatePDF() {  
        const { jsPDF } = window.jspdf;  
        const images = document.querySelectorAll('.pdf-img');  
          
        if (images.length === 0) return alert("الرجاء إضافة صور أولاً!");  
  
        const orientation = document.getElementById('orientation').value;  
        const pdf = new jsPDF({ orientation: orientation });  
        const pageWidth = pdf.internal.pageSize.getWidth();  
        const pageHeight = pdf.internal.pageSize.getHeight();  
  
        const btn = document.getElementById('generateBtn');  
        btn.disabled = true;  
        btn.innerText = "جاري المعالجة...";  
  
        for (let i = 0; i < images.length; i++) {  
            if (i > 0) pdf.addPage();  
            // إضافة الصورة مع ترك هامش بسيط (10 ملم)  
            pdf.addImage(images[i].src, 'JPEG', 10, 10, pageWidth - 20, pageHeight - 20);  
        }  
  
        pdf.save("converted_images.pdf");  
        btn.disabled = false;  
        btn.innerText = "حفظ كـ PDF";  
    }  
</script>  
  
</body>  
</html>  
