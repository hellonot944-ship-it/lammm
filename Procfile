web: gunicorn lamlibaas_api.wsgi --workers 2 --threads 2 --log-file - --bind 0.0.0.0:${PORT:-8000}
release: python manage.py migrate --noinput && mkdir -p staticfiles && python manage.py collectstatic --noinput --clear
