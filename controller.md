## return
```
    public function index()
    {
        $commits = Commit::all();

        return view('commits.index', [
            'commits' => $commits,
        ]);
    }
```

## redirect
https://blog.capilano-fw.com/?p=566