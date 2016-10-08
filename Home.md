08-10-2016
## learn canvas 2D on android
``JAVA

package com.android.loc.com.drawejva;

import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.Rect;
import android.util.AttributeSet;
import android.view.View;

/**
 * Created by fcsdev on 10/8/16.
 */

public class DrawViewCanVas extends View {
    public DrawViewCanVas(Context context) {
        super(context);
    }

    /**
     * if you want draw you can
     * create spaint
     */
    // phuong thuc dung de ve
    // construster
    public DrawViewCanVas(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    public DrawViewCanVas(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
    }

    public DrawViewCanVas(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
        super(context, attrs, defStyleAttr, defStyleRes);
    }


    /***
     * The most important step in drawing a custom view is to override the
     * onDraw() method. The parameter to onDraw() is a Canvas object that the view can use to draw itself. The Canvas class defines methods for drawing text, lines, bitmaps, and many other graphics primitives. You can use these methods in onDraw() to create your custom user interface (UI).
     * <p>
     * Before you can call any drawing methods, though,
     * it's necessary to create a Paint object. The next section discusses Paint in more detail.
     */

    /*
    * thuc hien ghi de len cac phuong thuc ondraw co sang
    *  phuowng thuc dung de thuc hien ve len ban  than
    * on draw luc nao cung di theo pain
    * */

    /**
     * thuc hien tam mot hinh v
     **/
    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        Paint paint = new Paint();
        paint.setStyle(Paint.Style.STROKE);
        paint.setColor(Color.RED);// set color cho pain do d

        canvas.drawPaint(paint);
        int left = 100;
        int top = left;
        int right = 200;
        int bottom = right;
        paint.setColor(Color.parseColor("#CD5C5C"));// thuc hien set color
        canvas.drawRect(new Rect(left, top, right, bottom), paint);
        canvas.drawCircle(0, 0, 50, paint);

    }
}



``