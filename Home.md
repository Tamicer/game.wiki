Welcome to the game wiki!

```

package com.tamic.number;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RelativeLayout;
import android.widget.TextView;
import android.widget.Toast;

import java.sql.Array;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

public class MainActivity extends AppCompatActivity {

    private RelativeLayout mContentMain;
    private EditText mTargetNumber;
    private EditText mTips;
    private TextView mAnswerNumber;
    private Button mBtnAnwser;
    private Integer[] a1 = {1, 2, 3, 4};
    private Integer[] a2 = {5, 6, 7, 8};
    private Integer[] a3 = {0, 9};

    private Integer right_answers = 0000;//目标答案
    private String tips_info = "0A0B";//我给程序的提示信息
    private int anwserNumber;//程序猜测的答案
    private int count = 0;//程序回答次数
    private List<List<Integer>> maybelist = new ArrayList<>();//可能的数字集合
    int countA = 0;//?A
    int countB = 0;//?B

    List<List<Integer>> list = new ArrayList<>();
    List<Integer> temp = new ArrayList<>();

    public MainActivity() {
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Toolbar toolbar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
        init();
    }

    private void init() {

   /*     //可能的答案数组（0-9）
        for (int i = 0; i < 10; i++) {
            maybelist.add(i);
        }*/
        //提供的三组测试数组
        list.add(Arrays.asList(a1));
        list.add(Arrays.asList(a2));
        list.add(Arrays.asList(a3));

        mContentMain = (RelativeLayout) findViewById(R.id.content_main);
        mTargetNumber = (EditText) findViewById(R.id.target_number);
        mTips = (EditText) findViewById(R.id.tips);

        mAnswerNumber = (TextView) findViewById(R.id.answer_number);
        mBtnAnwser = (Button) findViewById(R.id.btn_anwser);
        mBtnAnwser.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View view) {

                right_answers = Integer.parseInt(mTargetNumber.getText().toString());

                if (count > 5) {
                    Toast.makeText(MainActivity.this, "5次机会已用完", Toast.LENGTH_SHORT).show();
                    return;
                }

                //让程序答题
                compute();

                // test();
            }
        });


    }

    private void test() {

        Integer[] b = new Integer[3];
        Integer[] b2 = new Integer[1];
        comb(a1, b, a1.length, 3, 0);
        comb(a2, b2, a2.length, 1, 0);
    }

    private void compute() {
        if (count <= 5) {
            tips_info = mTips.getText().toString();
            if (tips_info != null && tips_info.length() >= 4) {
                countA = Integer.parseInt(tips_info.substring(0, 1));
                countB = Integer.parseInt(tips_info.substring(2, 3));
            } else {
                countA = -1;
                countB = -1;
            }
            List curentListAnswer = check(countA, countB, count);
            String curentnum = "";

            for (int i = 0; i < curentListAnswer.size(); i++) {
                curentnum = curentnum + curentListAnswer.get(i);
                if (Integer.parseInt(curentnum) == right_answers) {
                    Toast.makeText(MainActivity.this, "我猜对了", Toast.LENGTH_SHORT).show();
                    mBtnAnwser.setEnabled(false);
                }

            }
            mAnswerNumber.setText(curentnum);
            count++;
        }
    }


    private List check(int countA, int countB, int time) {
        List temp = new ArrayList();
        String anwserString = "";

        if (countA == -1 || countB == -1) {
            maybelist.add(time, Arrays.asList(a1));
            return list.get(time);
        }

        int maxA = 3;
        int maxB = 4;

        for (int i = 0; i <= countA; i++) {
            for (int j = 0; j <= countB; j++) {
                if (i == maxA) {
                    Integer[] resultA = new Integer[maxA];
                    comb(a1, resultA, a1.length, maxA, 0);
                    Integer[] resultB = new Integer[4 - maxA];
                    comb(a2, resultB, a2.length, maxA, 0);
                    // maybelist.add();
                    anwserString = maybelist.get(i - maxA).toString();
                    return maybelist.get(i - maxA);
                }

                if (j == maxB) {
                    Collections.reverse(maybelist.get(i - maxA));
                    anwserString = maybelist.get(i - maxA).toString();
                    return maybelist;
                }
                if (i == j) {
                    if (i == 0) {
                        //temp.add(a1);
                        maybelist.add(Arrays.asList(a2));
                        maybelist.add(Arrays.asList(a3));
                        list.remove(Arrays.asList(a1));
                        return list.get(i);
                    }

                    if (i == 2) {
                        for (int k = 0; k < a1.length; i++) {
                            list.remove(a2);
                            list.remove(a3);
                            temp = list.get(2 - i);

                            if (k >= i) {
                                int t;
                                t = a1[k];
                                a1[k] = a1[k + 1];
                                a1[k + 1] = t;
                                maybelist.add(Arrays.asList(a1));
                                break;
                            } else {
                                a1[k] = a1[k];
                            }
                        }
                        return maybelist.get(0);
                    }

                }
            }
            // maybelist.add(i);
        }


      /*   if (time == 1) {
            if (countA == 0 && countB == 0) {
                temp.add(a1);
                List l = Arrays.asList(a2);
                //l.addAll(Arrays.asList(a3));
                maybelist.remove(temp);
                maybelist.add(Arrays.asList(a3));
                maybelist.add(l);

                anwserString = list.get(time).toString();
                list.remove(temp);
                return anwserString;

            }

            for (int i = 0; i <= countA; i--) {
                for (int j = 0; j <= countB; j--) {
                    if (i == maxA) {
                        Integer[] resultA = new Integer[maxA];
                        comb(a1, resultA, a1.length, maxA, 0);
                        Integer[] resultB = new Integer[4 - maxA];
                        comb(a2, resultB, a2.length, maxA, 0);
                        // maybelist.add();
                        anwserString = maybelist.get(i - maxA).toString();
                        return anwserString;
                    }

                    if (j == maxB) {
                        Collections.reverse(maybelist.get(i - maxA));
                        anwserString = maybelist.get(i - maxA).toString();
                        return anwserString;
                    }
                    if (i == j) {
                        if (i == 4 - i) {
                            temp.add(a1);
                            List l = Arrays.asList(a2);
                            l.addAll(Arrays.asList(a3));
                            maybelist.add(l);
                            list.remove(temp);
                            for (int k = 0; i < list.get(time).size(); k++) {
                                anwserString = anwserString + list.get(time).get(k);
                            }
                            return anwserString;
                        }

                    }
                }
                // maybelist.add(i);
            }

           if (countA == 0 && countB == 2) {
                maybelist.add(Arrays.asList(a1));

                return anwserString;
            }
            if (countA == 2 && countB == 2) {
                for (int i = 0; i < a1.length; i++) {
                    list.remove(a2);
                    list.remove(a3);
                    maybelist.add(Arrays.asList(a1));
                }
                return (maybelist.get(0)).toString();
            }

            if (countA == 1 && countB == 0) {
                for (int i = 0; i < a1.length; i++) {
                    nP(list);
                }
            }
            if (countA == 1 && countB == 2) {
                for (int i = 0; i < a1.length; i++) {

                }

            }

            if (countA == 3) {
                for (int i = 0; i < a1.length; i++) {

                }
            }

            if (countB == 3) {
                for (int i = 0; i < a2.length; i++) {

                }
            }
        }*/
        return list.get(0);


    }


    /**
     * 输出从数组a的n个元素中选出m个元素的组合
     */

    public void comb(Integer[] a, Integer[] b, int n, int m, final int M) {
        for (int i = n; i >= m; i--) {
            b[m - 1] = a[i - 1];
            if (m > 1) {
                comb(a, b, i - 1, m - 1, M);
            } else {
                for (int j = M - 1; j >= 0; j--) {
                    //Log.d("lyk", a[b[j]] + " ");
                    System.out.print(a[b[j]] + " ");
                    if (j == 0) {

                    }
                }
            }
        }
        Log.d("lyk", a + "中包含的数据: " + Arrays.asList(b).toString());

    }

}



```