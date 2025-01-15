# Master from folder/resources/views/layouts
```html
<html>
    <head>
        <title>@yield('title')</title>
    </head>
    <body>
        <!--
        @section('header')
            <a href="{{ route('user.index') }}">Home</a> | <a href="{{ route('user.index') }}">Add User</a>
        @show
        -->
        @section('header')
            <a href="{{ route('user.index') }}">Home</a>
        
        
        @if(Session::has('flash_message'))
            <div style="color:green; border:1px solid #aaa; padding:4px; margin-top:10px">
                {{ Session::get('flash_message') }}
            </div>
        @endif

        @if($errors->any())
            <div style="color:red; border:1px solid #aaa; padding:4px; margin-top:10px">
                @foreach($errors->all() as $error)
                    {{ $error }}
                @endforeach
            </div>
        @endif
        
        <div>           
            @yield('content')
        </div>
        
        <div>
            Footer @ 2016
        </div>  
    </body>
</html>
```

# Index Page from folder/resources/user

```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content') 
    <h1>{{ $title }}</h1>
    
    @if(Auth::check())
        Logged in as:
        
        
            Name: {{ Auth::user()->name }}<br>
            Email: {{ Auth::user()->email }}<br>
            
            <a href="{{ url('user/account') }}">My Account</a> | 
            <a href="{{ url('user/logout') }}">Logout</a> <!-- Can use url() or route() helper functions for URL -->
        
    @else
        
            <a href="{{ route('user.login') }}">Login</a> | 
            <a href="{{ route('user.register') }}">Register</a> 
        
    @endif
        
@endsection
```

# Login page from folder/resources/user

```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content') 
    <h1>{{ $title }}</h1>
    
    @if(Auth::check())
        Logged in as:
        
        
            Name: {{ Auth::user()->name }}<br>
            Email: {{ Auth::user()->email }}<br>
            
            <a href="{{ url('user/account') }}">My Account</a> | 
            <a href="{{ url('user/logout') }}">Logout</a> <!-- Can use url() or route() helper functions for URL -->
        
    @else
        
            <a href="{{ route('user.login') }}">Login</a> | 
            <a href="{{ route('user.register') }}">Register</a> 
        
    @endif
        
@endsection
```
# Register page from folder/resources/views/user
```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content')

    <h1>{{ $title }}</h1>

    <form action="{{ route('user.store') }}" method="POST">
    @csrf
    <input type="hidden" name="_token" value="{{ csrf_token() }}">

    <table>
        <tr>
            <td><label for="name" class="control-label">Name</label></td>
            <td>
                <input type="text" name="name" id="name" class="form-control" size="40">
            </td>
        </tr>
        <tr>
            <td><label for="email" class="control-label">Email</label></td>
            <td>
                <input type="email" name="email" id="email" class="form-control" size="40">
            </td>
        </tr>
        <tr>
            <td><label for="password" class="control-label">Password</label></td>
            <td>
                <input type="password" name="password" id="password" class="form-control" size="64">
            </td>   
        </tr>
        <tr>
            <td><label for="password_confirmation" class="control-label">Confirm Password</label></td>
            <td>
                <input type="password" name="password_confirmation" id="password_confirmation" class="form-control" size="64">
            </td>
        </tr>
        <tr>
            <td></td>
            <td>
                <button type="submit" class="btn btn-submit">Submit</button>
            </td>
        </tr>
    </table>
</form>


@endsection
```

# Account Page from folder/resources/user

```html
@extends('layouts.master')

@section('title', $title)

@section('sidebar')
    @parent
    // you can add something here
@endsection

@section('content') 
    <h1>{{ $title }}</h1>
    
    Middleware page !!
        
@endsection
```