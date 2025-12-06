.        h1 { font-size: 2.5rem; margin-bottom: 1rem; color: var(--success); } 
        .details { background: #f1f5f9; border-radius: 15px; padding: 2rem; margin: 2rem 0; text-align: left; } 
        [data-theme="dark"] .details { background: #334155; } 
        .detail-row { display: flex; justify-content: space-between; padding: 0.8rem 0; border-bottom: 1px solid #e2e8f0; } 
        [data-theme="dark"] .detail-row { border-color: #475569; } 
        .detail-row:last-child { border: none; } 
        .label { font-weight: 600; color: #475569; } 
        [data-theme="dark"] .label { color: #cbd5e1; } 
        .back-btn { 
            display: inline-block; background: var(--primary); color: white; padding: 1rem 2rem; 
            border-radius: 50px; text-decoration: none; font-weight: 600; margin-top: 2rem; 
        } 
        .back-btn:hover { background: #4f46e5; } 
    </style> 
</head> 
<body data-theme="light"> 
    <div class="container"> 
        <div class="card"> 
            <div class="icon"><i class="fas fa-check-circle"></i></div> 
            <h1>Congratulations, <?= htmlspecialchars($name) ?>!</h1> 
            <p>Your registration has been successfully completed.</p> 
            <div class="details"> 
                <div class="detail-row"><span class="label">Full Name</span><span><?= htmlspecialchars($name) ?></span></div> 
                <div class="detail-row"><span class="label">Email</span><span><?= htmlspecialchars($email) ?></span></div> 
                <div class="detail-row"><span class="label">Phone</span><span><?= htmlspecialchars($phone) ?></span></div> 
                <div class="detail-row"><span class="label">Date of Birth</span><span><?= date('d M Y', strtotime($dob)) 
?></span></div> 
                <div class="detail-row"><span class="label">Gender</span><span><?= $gender ?></span></div> 
                <div class="detail-row"><span class="label">Branch</span><span><strong><?= $branchName ?> (<?= $branch 
?>)</strong></span></div> 
                <div class="detail-row"><span class="label">Address</span><span><?= nl2br(htmlspecialchars($address)) 
?></span></div> 
            </div> 
            <a href="index.php" class="back-btn"><i class="fas fa-arrow-left"></i> Register Another Student</a> 
        </div> 
    </div> 
</body> 
</html>         h1 { font-size: 2.5rem; margin-bottom: 1rem; color: var(--success); } 
        .details { background: #f1f5f9; border-radius: 15px; padding: 2rem; margin: 2rem 0; text-align: left; } 
        [data-theme="dark"] .details { background: #334155; } 
        .detail-row { display: flex; justify-content: space-between; padding: 0.8rem 0; border-bottom: 1px solid #e2e8f0; } 
        [data-theme="dark"] .detail-row { border-color: #475569; } 
        .detail-row:last-child { border: none; } 
        .label { font-weight: 600; color: #475569; } 
        [data-theme="dark"] .label { color: #cbd5e1; } 
        .back-btn { 
            display: inline-block; background: var(--primary); color: white; padding: 1rem 2rem; 
            border-radius: 50px; text-decoration: none; font-weight: 600; margin-top: 2rem; 
        } 
        .back-btn:hover { background: #4f46e5; } 
    </style> 
</head> 
<body data-theme="light"> 
    <div class="container"> 
        <div class="card"> 
            <div class="icon"><i class="fas fa-check-circle"></i></div> 
            <h1>Congratulations, <?= htmlspecialchars($name) ?>!</h1> 
            <p>Your registration has been successfully completed.</p> 
            <div class="details"> 
                <div class="detail-row"><span class="label">Full Name</span><span><?= htmlspecialchars($name) ?></span></div> 
                <div class="detail-row"><span class="label">Email</span><span><?= htmlspecialchars($email) ?></span></div> 
                <div class="detail-row"><span class="label">Phone</span><span><?= htmlspecialchars($phone) ?></span></div> 
                <div class="detail-row"><span class="label">Date of Birth</span><span><?= date('d M Y', strtotime($dob)) 
?></span></div> 
                <div class="detail-row"><span class="label">Gender</span><span><?= $gender ?></span></div> 
                <div class="detail-row"><span class="label">Branch</span><span><strong><?= $branchName ?> (<?= $branch 
?>)</strong></span></div> 
                <div class="detail-row"><span class="label">Address</span><span><?= nl2br(htmlspecialchars($address)) 
?></span></div> 
            </div> 
            <a href="index.php" class="back-btn"><i class="fas fa-arrow-left"></i> Register Another Student</a> 
        </div> 
    </div> 
</body> 
</html>         h1 { font-size: 2.5rem; margin-bottom: 1rem; color: var(--success); } 
        .details { background: #f1f5f9; border-radius: 15px; padding: 2rem; margin: 2rem 0; text-align: left; } 
        [data-theme="dark"] .details { background: #334155; } 
        .detail-row { display: flex; justify-content: space-between; padding: 0.8rem 0; border-bottom: 1px solid #e2e8f0; } 
        [data-theme="dark"] .detail-row { border-color: #475569; } 
        .detail-row:last-child { border: none; } 
        .label { font-weight: 600; color: #475569; } 
        [data-theme="dark"] .label { color: #cbd5e1; } 
        .back-btn { 
            display: inline-block; background: var(--primary); color: white; padding: 1rem 2rem; 
            border-radius: 50px; text-decoration: none; font-weight: 600; margin-top: 2rem; 
        } 
        .back-btn:hover { background: #4f46e5; } 
    </style> 
</head> 
<body data-theme="light"> 
    <div class="container"> 
        <div class="card"> 
            <div class="icon"><i class="fas fa-check-circle"></i></div> 
            <h1>Congratulations, <?= htmlspecialchars($name) ?>!</h1> 
            <p>Your registration has been successfully completed.</p> 
            <div class="details"> 
                <div class="detail-row"><span class="label">Full Name</span><span><?= htmlspecialchars($name) ?></span></div> 
                <div class="detail-row"><span class="label">Email</span><span><?= htmlspecialchars($email) ?></span></div> 
                <div class="detail-row"><span class="label">Phone</span><span><?= htmlspecialchars($phone) ?></span></div> 
                <div class="detail-row"><span class="label">Date of Birth</span><span><?= date('d M Y', strtotime($dob)) 
?></span></div> 
                <div class="detail-row"><span class="label">Gender</span><span><?= $gender ?></span></div> 
                <div class="detail-row"><span class="label">Branch</span><span><strong><?= $branchName ?> (<?= $branch 
?>)</strong></span></div> 
                <div class="detail-row"><span class="label">Address</span><span><?= nl2br(htmlspecialchars($address)) 
?></span></div> 
            </div> 
            <a href="index.php" class="back-btn"><i class="fas fa-arrow-left"></i> Register Another Student</a> 
        </div> 
    </div> 
</body> 
</html>  # Rahul.github.io
