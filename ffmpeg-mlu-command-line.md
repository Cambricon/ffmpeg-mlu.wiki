【decoder】

./ffmpeg -y -vsync 0 -c:v h264_mludec -trace 1 -i <input_file> -f null -

./ffmpeg -y -vsync 0 -c:v h264_mludec -trace 1 -i <input_file> -vframes 10 <output_file>

./ffmpeg -y -vsync 0 -c:v hevc_mludec -trace 1 -i <input_file> -f null -

./ffmpeg -y -vsync 0 -c:v hevc_mludec -trace 1 -i <input_file> -vframes 10 <output_file>

./ffmpeg -c:v mjpeg_mludec -trace 1 -i xxx.jpeg -f null -

./ffmpeg -c:v mjpeg_mludec -trace 1 -i xxx.jpeg   ttt.yuv



【encoder】

./ffmpeg -benchmark -re -i <input_file> -c:v h264_mluenc -f null -

./ffmpeg -benchmark -re -i <input_file> -c:v h264_mluenc <output_file>

./ffmpeg -s 480x864 -pix_fmt nv12 -i 480x864_dec.yuv -c:v h264_mluenc -trace 1 <output_file>

 ./ffmpeg  -i  nv21.yuv -trace 1 -c:v mjpeg_mluenc -f null -

 ./ffmpeg  -i  nv21.yuv -trace 1 -c:v mjpeg_mluenc  out.jpeg

【transcode】

./ffmpeg -y -vsync 0 -c:v h264_mludec -i <input_file> -c:a copy -c:v h264_mluenc -b:v 5M <output_file_path>

./ffmpeg -y -vsync 0 -c:v h264_mludec -i <input_file> -c:a copy -c:v h264_mluenc -b:v 1M -s 1280x720 <output_file>

./ffmpeg -c:v h264_mludec -i <input_file> -c:a copy -c:v h264_mluenc -s 352x288 -f null -

