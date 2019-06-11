# 설치
* cmake
* python
* pip
```
pip install conan
pip install pyopenssl
```

# 환경변수 추가
* conan 경로 추가하기 
* %python_path%\Scripts
```
ex) C:\Python27\Scripts
```

# 빌드
## Window
```
mkdir build
cd build
conan install .. -s build_type=Debug -s compiler.runtime=MDd
cmake -DCMAKE_GENERATOR_PLATFORM=x64 ../
```