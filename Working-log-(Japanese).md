## 2019/8/30
- 大阪市大内のレポジトリからコピー。   
- GitHub用の修正
GitHub内の制約でファイルサイズが100MBを越えるものはレポジトリ管理にできない。(qgsdatファイル、2-03,2-04用の2つがこれに相当)　100MBを越えるファイルを取り扱うLFSという仕組みもあるのだが、Git以外にも別途Git-LFSをユーザー側でインストールする必要があるなど不便。そこで、qgsdatの2つのファイルをbz2形式で圧縮して100MB以下にし、それを解凍するコマンドを組み込んだ。それに関係するCMakefile.txt内の記述
````
add_custom_command (
  OUTPUT ${LIBLOFT}/Data/QGS/qgsdat-II-03.ascii
  COMMAND bunzip2 -k ${LIBLOFT}/Data/QGS/qgsdat-II-03.ascii.bz2
)

add_custom_command (
  OUTPUT ${LIBLOFT}/Had/Import/QGS/qgsdat-II-04
  COMMAND bunzip2 -k ${LIBLOFT}/Had/Import/QGS/qgsdat-II-04.bz2
)

add_custom_target (unzip ALL
  DEPENDS ${LIBLOFT}/Data/QGS/qgsdat-II-03.ascii
  DEPENDS ${LIBLOFT}/Had/Import/QGS/qgsdat-II-04
)
````
これに加えて、展開後のファイルを.gitignoreに追加しておいた。