```
    public function index()
    {
        $commits = Commit::all();

        return view('commits.index', [
            'commits' => $commits,
        ]);
    }
```