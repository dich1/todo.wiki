app/Http/routes.php
```
Route::get('commits/{id}', 'CommitsController@show');
Route::post('commits', 'CommitsController@store');
Route::put('commits/{id}', 'CommitsController@update');
Route::delete('commits/{id}', 'CommitsController@destroy');
Route::get('commits', 'CommitsController@index');
Route::get('commits/create', 'CommitsController@create');
Route::get('commits/{id}/edit', 'CommitsController@edit')->name('commits.edit');
```
↓
```
Route::get('/', 'MessagesController@index');
Route::resource('commits', 'CommitsController'); 
```
