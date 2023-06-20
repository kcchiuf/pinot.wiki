Welcome to the pinot wiki!

./docker-build.sh pinot_fork:snapshot-5.2 snapshot-5.2 https://github.com/your_own_fork/pinot.git
./docker-build.sh pinot:release-0.12.0-rc release-0.12.0-rc https://github.com/kcchiuf/pinot.git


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
dckr_pat_hYCG99bL8R3IJDcu-X--PB4IK0c

docker tag pinot:release-0.12.0-rc kcchiuf/pinot:t1
docker push kcchiuf/pinot:t1

git checkout -b 0.12.0-kc origin/release-0.12.0-rc

git checkout -b v23.5.3.24 origin/v23.5.3.24-stable

docker run -it -p 9000:9000 pinot:release-0.12.0-rc QuickStart -type batch

dockerhub
docker login -u kcchiuf
