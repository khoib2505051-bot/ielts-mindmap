<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>IELTS Writing Task 1 - The Full Blueprint Tree</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #f4f7f6; padding: 40px; margin: 0; }
        .tree { display: flex; flex-direction: column; align-items: center; width: 100%; }
        .tree ul { padding-top: 20px; position: relative; display: flex; justify-content: center; margin: 0; padding-left: 0; }
        .tree li { float: left; text-align: center; list-style-type: none; position: relative; padding: 20px 10px 0 10px; }
        
        /* Đường kẻ nối */
        .tree li::before, .tree li::after { content: ''; position: absolute; top: 0; right: 50%; border-top: 2px solid #adb5bd; width: 50%; height: 20px; }
        .tree li::after { right: auto; left: 50%; border-left: 2px solid #adb5bd; }
        .tree li:only-child::after, .tree li:only-child::before { display: none; }
        .tree li:only-child { padding-top: 0; }
        .tree li:first-child::before, .tree li:last-child::after { border: 0 none; }
        .tree li:last-child::before { border-right: 2px solid #adb5bd; border-radius: 0 5px 0 0; }
        .tree li:first-child::after { border-radius: 5px 0 0 0; }
        .tree ul ul::before { content: ''; position: absolute; top: 0; left: 50%; border-left: 2px solid #adb5bd; width: 0; height: 20px; }

        /* Các khối nội dung */
        .node { border: 1px solid #ced4da; padding: 12px 18px; text-decoration: none; color: #333; display: inline-block; border-radius: 10px; background: white; box-shadow: 0 4px 6px rgba(0,0,0,0.05); min-width: 150px; }
        .root { background: #1e293b; color: white; font-weight: bold; border: none; font-size: 1.2em; }
        .lvl-1 { background: #3b82f6; color: white; font-weight: bold; border: none; }
        
        .details { text-align: left; font-size: 0.85em; background: #ffffff; border-left: 4px solid #3b82f6; width: 220px; }
        .lesson-tag { font-weight: bold; color: #ef4444; font-size: 0.8em; margin-bottom: 5px; display: block; border-bottom: 1px solid #eee; }
        b { color: #2563eb; }
        i { color: #64748b; font-size: 0.9em; }
    </style>
</head>
<body>

<div class="tree">
    <ul>
        <li>
            <div class="node root">IELTS WRITING TASK 1 BLUEPRINT</div>
            <ul>
                <li>
                    <div class="node lvl-1">1. INTRODUCTION</div>
                    <ul>
                        <li>
                            <div class="node details">
                                <span class="lesson-tag">Lesson 3</span>
                                <b>Công thức SVOA:</b><br>
                                - <b>S:</b> Nguồn (The provided line graph)<br>
                                - <b>V:</b> illustrates/compares<br>
                                - <b>O:</b> Paraphrase topic (The Witness)<br>
                                - <b>A:</b> Time/Place boundaries
                            </div>
                        </li>
                    </ul>
                </li>

                <li>
                    <div class="node lvl-1">2. OVERVIEW</div>
                    <ul>
                        <li>
                            <div class="node details">
                                <span class="lesson-tag">Lesson 2</span>
                                <b>3 Mô hình (Patterns):</b><br>
                                - <b>A: Uniform</b> (Cùng tăng/giảm)<br>
                                - <b>B: Contrast</b> (Ngược chiều)<br>
                                - <b>C: Mixed</b> (Biến động)<br>
                                <i>"Overall, it is clear that..."</i>
                            </div>
                        </li>
                    </ul>
                </li>

                <li>
                    <div class="node lvl-1">3. BODY WRITING</div>
                    <ul>
                        <li>
                            <div class="node details">
                                <span class="lesson-tag">Lesson 1 & 3</span>
                                <b>3 Core Structures:</b><br>
                                1. S + V + Adv (Internal)<br>
                                2. There + be + Adj + N (Existential)<br>
                                3. S + saw/recorded + Adj + N (Witness)<br>
                                <b>Nối dữ liệu (Hooks):</b><br>
                                Prepositions: At, To, By, From-To
                            </div>
                        </li>
                        <li>
                            <div class="node details">
                                <span class="lesson-tag">Strategy</span>
                                <b>Grouping Logic:</b><br>
                                - Nhóm theo xu hướng (Trend)<br>
                                - Nhóm theo giá trị (Value)
                            </div>
                        </li>
                    </ul>
                </li>

                <li>
                    <div class="node lvl-1">4. PRECISION</div>
                    <ul>
                        <li>
                            <div class="node details">
                                <span class="lesson-tag">Lesson 1 & 2</span>
                                <b>Mức độ (Degrees):</b><br>
                                - Sharp / Dramatic (Mạnh)<br>
                                - Steady / Significant (Vừa)<br>
                                - Slight / Negligible (Nhẹ)<br>
                                <b>Absolute Phrase:</b><br>
                                "... , with the figure V-ing + #"
                            </div>
                        </li>
                    </ul>
                </li>
            </ul>
        </li>
    </ul>
</div>

</body>
</html>
