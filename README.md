# PHP-assignment-
Assignment for php
<?php
declare(strict_types=1);

require_once __DIR__ . '/StudentRecord.php';

header('Content-Type: text/plain');

$student = new StudentRecord('10987654', '  Ama Mensah  ');
echo "Record: {$student->studentId} - {$student->getName()}\n\n";

$attempts = [
    ['DCIT 201', 85],
    ['DCIT 203', 72.5],
    ['MATH 223', 64],
    ['STAT 221', 105],  // above 100
    ['DCIT 201', 90],   // duplicate
    ['dcit201', 60],    // bad format
];

foreach ($attempts as [$code, $score]) {
    $result = $student->addScore($code, $score) ? 'added' : 'rejected';
    echo "$code ($score): $result\n";
}

echo "\nCourses: {$student->getCourseCount()}\n";
echo "Average: {$student->getAverage()}\n\n";

foreach (['DCIT 201', 'DCIT 203', 'MATH 223', 'STAT 221'] as $code) {
    echo "$code grade: {$student->getGrade($code)}\n";
}
echo "\n";

try {
    $student->setName('   ');
} catch (InvalidArgumentException $e) {
    echo "Empty name: {$e->getMessage()}\n";
}

try {
    print_r($student->scores);
} catch (Error $e) {
    echo "Private access: {$e->getMessage()}\n";
}

try {
    $student->studentId = '11111111';
} catch (Error $e) {
    echo "Readonly change: {$e->getMessage()}\n";
}
