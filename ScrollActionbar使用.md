# 1. 设置全屏显示：
     StatusBarUtil.setImmersionStatusBar(this);

# 2. 设置：
        scrollView.setOnScrollChanging(imageView, new ObservableScrollView.OnOperateListener() {
            @Override
            public void onStart() {
                titleBarLayout.setBackgroundColor(Color.argb((int) 0, 129, 129, 129));//AGB由相关工具获得，或者美工提供
                textview.setTextColor(Color.argb((int) 0, 255, 255, 255));
            }

            @Override
            public void onChanging(float alpha) {
                titleBarLayout.setBackgroundColor(Color.argb((int) alpha, 255, 64, 129));
                textview.setTextColor(Color.argb((int) alpha, 255, 255, 255));
            }

            @Override
            public void onEnd() {
                titleBarLayout.setBackgroundColor(Color.argb((int) 255, 255, 64, 129));

                textview.setTextColor(Color.argb((int) 255, 255, 255, 255));
            }
        });

# 3. 滚动问题：
     <com.sinothk.widget.scrollActionbar.scrollView.ObservableScrollView
        android:id="@+id/scrollview"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <android.support.v4.widget.NestedScrollView xmlns:android="http://schemas.android.com/apk/res/android"
            android:layout_width="match_parent"
            android:layout_height="match_parent">


            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:descendantFocusability="blocksDescendants"
                android:orientation="vertical">

                <ImageView
                    android:id="@+id/imageview"
                    android:layout_width="match_parent"
                    android:layout_height="200dp"
                    android:background="@mipmap/top_img" />

                <TextView
                    android:layout_width="match_parent"
                    android:layout_height="50dp"
                    android:gravity="center"
                    android:text="我是翟浩浩" />

                <android.support.v7.widget.RecyclerView
                    android:id="@+id/recyclerView"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent" />
            </LinearLayout>
        </android.support.v4.widget.NestedScrollView>
    </com.sinothk.widget.scrollActionbar.scrollView.ObservableScrollView>
