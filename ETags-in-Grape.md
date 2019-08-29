# ETags

It's common practice to use ETags in REST APIs. If a client passes an ETag header to an API and the ETags don't match, the server will respond with a 200 OK and its response body. If the ETags match, it will return a 304 Not Modified.

Let's say we have an iPhone app that is displaying categories. It's unnecessary to call an API asking for the categories every time a user views them. So we store them on the device with the current version (ETag).

1. User taps "Categories".
2. iPhone calls API for the list of categories, including an ETag.
3. iPhone receives the data, stores them along with the ETag passed back.
4. If the iPhone passes the ETag back to the API a second time and they match, the API returns 304 not modified error. No need to invalidate the categories in the cache.

Now how do you do this in Grape? Simple! Make a helper method that can compare ETags.

    helpers do
        def compare_etag(respond_etag)
            respond_etag = respond_etag.to_s
            error!("Not Modified", 304) if request.env["HTTP_IF-NONE-MATCH"] == respond_etag

            header "ETag", respond_etag
        end
    end

Usage:

    get '/hello' do
        compare_etag(Time.now.day)
        
        "World"
    end

Testing:

    it "should return a 304 not modified" do
        get "/categories"
        last_response.status.should == 200
    
        @category_etag = last_response.header["ETag"]
    
        get "/categories", nil, { "HTTP_IF-NONE-MATCH" => @category_etag }
        last_response.status.should == 304
    end

Checksum tables:

    checksum = ActiveRecord::Base.connection.select_all("CHECKSUM TABLE #{Category.table_name}").to_a.first["Checksum"]
    compare_etag(checksum)