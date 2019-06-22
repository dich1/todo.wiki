```
    public function index()
    {
        $commits = Commit::all();

        return view('commits.index', [
            'commits' => $commits,
        ]);
    }
```
```
    public function index()
    {
        $commitGroup = CommitGroup::all();

        return view('commitGroup.index', [
            'commitGroup' => $commitGroup,
        ]);
    }
```