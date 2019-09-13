You can fetch chart data remotely by setting `json?` to `true`

    class UserMetric < ApplicationMetric
      def json?
        true
      end
    end

And then adding `mount Metricky::Engine => '/metricky'` in your `routes.rb`

There are limitations:
* You can't pass in options (as of 0.8.6) like `current_user`