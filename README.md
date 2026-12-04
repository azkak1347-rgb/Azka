
package com.aplikasi.multitools;

import android.app.Service;
import android.content.Intent;
import android.graphics.Color;
import android.graphics.PixelFormat;
import android.media.AudioFormat;
import android.media.AudioManager;
import android.media.AudioRecord;
import android.media.AudioTrack;
import android.media.MediaRecorder;
import android.os.Handler;
import android.os.IBinder;
import android.os.Looper;
import android.view.Gravity;
import android.view.MotionEvent;
import android.view.View;
import android.view.WindowManager;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.widget.Toast;

public class FloatingMenuService extends Service {

    private WindowManager windowManager;
    private LinearLayout floatingLayout;
    private WindowManager.LayoutParams params;

    private boolean isTapAktif = false;
    private boolean isSuaraAktif = false;
    private Handler tapHandler = new Handler(Looper.getMainLooper());

    // Koordinat target tap (bisa diubah sesuai posisi tombol di game)
    private float targetX = 540f;
    private float targetY = 1200f;

    @Override
    public void onCreate() {
        super.onCreate();
        windowManager = (WindowManager) getSystemService(WINDOW_SERVICE);

        // 1. Membuat Wadah Panel Mengambang
        floatingLayout = new LinearLayout(this);
        floatingLayout.setOrientation(LinearLayout.VERTICAL);
        floatingLayout.setBackgroundColor(Color.parseColor("#DD1E1E2E"));
        floatingLayout.setPadding(20, 20, 20, 20);

        TextView judul = new TextView(this);
        judul.setText("≡ Geser Panel");
        judul.setTextColor(Color.WHITE);
        judul.setPadding(0, 0, 0, 12);
        floatingLayout.addView(judul);

        // 2. Tombol Auto-Tap
        Button btnTap = new Button(this);
        btnTap.setText("Tap: OFF");
        btnTap.setOnClickListener(v -> {
            if (AutoTapService.instance == null) {
                Toast.makeText(this, "Aktifkan izin Aksesibilitas dulu!", Toast.LENGTH_SHORT).show();
                return;
            }
            isTapAktif = !isTapAktif;
            btnTap.setText(isTapAktif ? "Tap: ON" : "Tap: OFF");
            if (isTapAktif) mulaiLoopTap();
        });
        floatingLayout.addView(btnTap);

        // 3. Tombol Pengubah Suara
        Button btnSuara = new Button(this);
        btnSuara.setText("Suara AI: OFF");
        btnSuara.setOnClickListener(v -> {
            isSuaraAktif = !isSuaraAktif;
            btnSuara.setText(isSuaraAktif ? "Suara AI: ON" : "Suara AI: OFF");
            if (isSuaraAktif) mulaiUbahSuara();
        });
        floatingLayout.addView(btnSuara);

        // 4. Tombol Tutup Panel
        Button btnTutup = new Button(this);
        btnTutup.setText("Tutup");
        btnTutup.setOnClickListener(v -> stopSelf());
        floatingLayout.addView(btnTutup);

        // Aturan Tampilan Overlay Android
        params = new WindowManager.LayoutParams(
                WindowManager.LayoutParams.WRAP_CONTENT,
                WindowManager.LayoutParams.WRAP_CONTENT,
                WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
                WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
                PixelFormat.TRANSLUCENT
        );
        params.gravity = Gravity.TOP | Gravity.START;
        params.x = 100;
        params.y = 300;

        // Fitur Geser Panel saat Disentuh
        judul.setOnTouchListener(new View.OnTouchListener() {
            private int initialX, initialY;
            private float initialTouchX, initialTouchY;

            @Override
            public boolean onTouch(View v, MotionEvent event) {
                switch (event.getAction()) {
                    case MotionEvent.ACTION_DOWN:
                        initialX = params.x;
                        initialY = params.y;
                        initialTouchX = event.getRawX();
                        initialTouchY = event.getRawY();
                        return true;
                    case MotionEvent.ACTION_MOVE:
                        params.x = initialX + (int) (event.getRawX() - initialTouchX);
                        params.y = initialY + (int) (event.getRawY() - initialTouchY);
                        windowManager.updateViewLayout(floatingLayout, params);
                        return true;
                }
                return false;
            }
        });

        windowManager.addView(floatingLayout, params);
    }

    // Loop Tap Otomatis setiap 400 milidetik
    private void mulaiLoopTap() {
        tapHandler.postDelayed(new Runnable() {
            @Override
            public void run() {
                if (isTapAktif && AutoTapService.instance != null) {
                    AutoTapService.instance.lakukanTap(targetX, targetY);
                    tapHandler.postDelayed(this, 400);
                }
            }
        }, 400);
    }

    // Mesin Pengubah Nada Suara Real-Time (Gunakan headset agar tidak berdengung)
    private void mulaiUbahSuara() {
        new Thread(() -> {
            int sampleRateIn = 16000;
            int sampleRateOut = 22500; // Menaikkan frekuensi = suara lebih tinggi/cempreng
            int bufferSize = AudioRecord.getMinBufferSize(
                    sampleRateIn, AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);

            try {
                AudioRecord recorder = new AudioRecord(
                        MediaRecorder.AudioSource.MIC, sampleRateIn,
                        AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT, bufferSize);

                AudioTrack player = new AudioTrack(
                        AudioManager.STREAM_MUSIC, sampleRateOut,
                        AudioFormat.CHANNEL_OUT_MONO, AudioFormat.ENCODING_PCM_16BIT,
                        bufferSize, AudioTrack.MODE_STREAM);

                short[] buffer = new short[bufferSize];
                recorder.startRecording();
                player.play();

                while (isSuaraAktif) {
                    int read = recorder.read(buffer, 0, buffer.length);
                    if (read > 0) {
                        // Di titik ini data 'buffer' juga bisa dikirim ke API AI Voice jika pakai internet
                        player.write(buffer, 0, read);
                    }
                }

                recorder.stop();
                recorder.release();
                player.stop();
                player.release();
            } catch (SecurityException e) {
                e.printStackTrace();
            }
        }).start();
    }

    @Override
    public void onDestroy() {
        super.onDestroy();
        isTapAktif = false;
        isSuaraAktif = false;
        if (floatingLayout != null) windowManager.removeView(floatingLayout);
    }

    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
}
