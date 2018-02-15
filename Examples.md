Convert Audio to MP3
```php
$FFmpeg = new FFmpeg();
$FFmpeg->input( 'input.wav' );
$FFmpeg->set('vn' );
$FFmpeg->audioSamplingFrequency('44100');
$FFmpeg->set('ac', '2');
$FFmpeg->audioBitrate('ab', '192k');
$FFmpeg->output( 'output.mp3', 'mp3');
$FFmpeg->ready();
```