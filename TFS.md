tfs

@kaorun55さんの、以下のブログに刺激を受けたので、
TFSのAPIを使って、変更セットの情報を取得しようと思います。

    参考資料
    TFS Advent Calendarの2日目・TFSの作業項目(チケット)をAPIで登録する #tfsug
    http://kaorun55.hatenablog.jp/entry/2011/12/02/235136
    ↑こちらから重要な部分抜き取ってきてます(笑)

    TFS2010サーバに接続する

//接続に必要な情報を用意
Uri oUri = new Uri("http://TfsServerName:8080/tfs/");
NetworkCredential oCredential = new NetworkCredential("User", "Password");
string oCollectionName = "ProjectCollectionName";

//TfsConfigurationServerに接続
TfsConfigurationServer oConfigurationServer = new TfsConfigurationServer(oUri, oCredential);

TfsConfigurationServerはTFSへの接続の役割を果たすようです
ここで、例外が発生する場合は、TFSへの接続に失敗したことになります。

    構成管理サーバにアクセスする

次に、構成管理サーバにアクセスします。

//構成管理サーバ
VersionControlServer oVersioncontrolServer = null;

//TFS内の、コレクションのリストを取得する
ReadOnlyCollection<CatalogNode> oCollectionNodes =
    oConfigurationServer.CatalogNode.QueryChildren(
        new[] { CatalogResourceTypes.ProjectCollection },
        false, CatalogQueryOptions.None);

//コレクションのリストから、必要なコレクションを取得する
foreach (CatalogNode oNodeItem in oCollectionNodes)
{
    Guid oCollectionId =
        new Guid(oNodeItem.Resource.Properties["InstanceId"]);
    TfsTeamProjectCollection oTeamProjectCollection =
        oConfigurationServer.GetTeamProjectCollection(oCollectionId);

    //コレクション名でフィルタする
    if (oTeamProjectCollection.Name != oCollectionName)
    {
        continue;
    }

    //構成管理サーバオブジェクトを設定
    oVersioncontrolServer
        = (VersionControlServer)oTeamProjectCollection.GetService(
            typeof(VersionControlServer));
}
if (oVersioncontrolServer == null)
{
    throw new ArgumentException("error");
}

VersionControlServerが取得できればOKです。
ここで、TFS2010の変更セットは、プロジェクトコレクションの単位で管理されているので、
チームプロジェクトではなく、プロジェクトコレクションの構成管理サーバという感じになるみたいです。

    変更セットを取得する

構成管理サーバオブジェクトが取得できたら、構成管理に関する操作を実行できます。
シェルブセットのチェックインや削除、履歴の取得、ワークスペースの追加／削除などできるようです↓

VersionControlServer Class (ENGLISH)
http://msdn.microsoft.com/en-us/library/microsoft.teamfoundation.versioncontrol.client.versioncontrolserver.aspx

今日は、変更セットIDの0番から最新の番号までの変更セットの一覧を取得しています。

//変更セットの最新番号
int iLatest = oVersioncontrolServer.GetLatestChangesetId();

//変更セットを取得
List<Changeset> oChangesetList = new List<Changeset>();
for (int i = iLatest; i != 0; i--)
{
    Changeset oChangeset = oVersioncontrolServer.GetChangeset(i);
    oChangesetList.Add(oChangeset);
}

    変更セットから情報を取得する

Changesetオブジェクトには、変更セットの情報が詰まってます。
日時や、ユーザ名、コメント などなど、これらの情報を必要に応じて抜き出します。

MSDN Changeset Class (ENGLISH)
http://msdn.microsoft.com/en-us/library/bb170151.aspx

//例：データグリッドビューに表示してみる
dataGridView1.Rows.Add(oChangesetList.Count);
for (int i = 0; i < oChangesetList.Count; i++)
{
    //変更セット番号
    dataGridView1.Rows[i].Cells[0].Value = oChangesetList[i].ChangesetId.ToString();
    //チェックイン日
    dataGridView1.Rows[i].Cells[1].Value = oChangesetList[i].CreationDate.ToString();
    //ユーザ名
    dataGridView1.Rows[i].Cells[2].Value = oChangesetList[i].Owner.ToString();
    //コメント
    dataGridView1.Rows[i].Cells[3].Value = oChangesetList[i].Comment.ToString();
}

以上で、指定したプロジェクトコレクションから
変更セットの情報を取得することができました。
オリジナルでTFSの構成管理に関するツールを作るときに使えると思います。